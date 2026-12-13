# 修复微信发送单独图片时 TLS 连接断开导致无法存储的问题

-   **记录日期**：2026-12-13
-   **当前状态**：待排查 / 待修复

## 1\. 问题描述

在微信渠道发送**单独的图片**时，附件无法正常下载并保存到本地 Vault，出现如下报错：

```text
wechat-image-1.jpg: Client network socket disconnected before secure TLS connection was established
```

## 2\. 复现步骤

1.  连接并启用微信渠道（`wechat`）。
2.  在微信中直接向机器人发送一张单独的图片（不带文字或仅图片消息）。
3.  观察日记记录或回执，出现 `wechat-image-1.jpg` 保存失败及上述 TLS 握手前连接断开报错。

## 3\. 相关代码定位（排查起点）

1.  **图片附件构造与下载入口**：`src/channels/wechat.js`
    
    -   `itemAttachment()`（约第 216-222 行）：识别 `item.type === 2`（`image_item.media`），生成 `wechat-image-1.jpg` 并通过 `downloadIlinkMedia()` 拉取。
    -   `downloadIlinkMedia()`（约第 38-50 行）：使用 `media.full_url` 或 `${CDN_BASE_URL}/download?encrypted_query_param=...`（`https://novac2c.cdn.weixin.qq.com/c2c`）调用 `safeFetch()` 下载并做 `aes-128-ecb` 解密。
2.  **安全网络请求与 DNS / TLS 层**：`src/core/network.js`
    
    -   `safeFetch()` 与 `validateResolvedHost()`：检查对 `novac2c.cdn.weixin.qq.com`（或 `media.full_url` 对应域名）的 DNS 解析、直连 IP 绑定、`servername`（SNI）、代理环境及 TLS 握手行为。
3.  **附件落盘调度**：`src/core/diary.js`
    
    -   `DiaryService.materializeAttachment()` 与 `capture()`（约第 96-171 行）：调用 `attachment.load()` 并捕获保存失败写入 `attachmentFailures`。

## 4\. 后续重点排查方向

-   **网络 / 代理与直连方式**：`safeFetch` 是否绕过了系统代理（或本地代理/VPN 导致 Fake-IP / 透明代理干扰），以及 Node `https.request` 针对 `novac2c.cdn.weixin.qq.com` 建连时是否触发了 `lookup` / `servername` / IPv6 优先连接失败。
-   **URL 来源差异**：确认微信单图消息返回的是 `media.full_url` 还是仅 `encrypt_query_param`，以及该域名是否被 `isOfficialWechatRemoteUrl` / `TRUSTED_SYNTHETIC_DNS_SUFFIXES`（`weixin.qq.com`）处理异常（例如 DoH 返回的 IP 在当前网络下无法建立 TLS）。
-   **重试机制**：CDN 偶发或首包建连断链时，`downloadIlinkMedia()` 当前没有重试逻辑，可评估是否需要针对网络瞬断做有限次重试或回退策略。
-   **对比其他媒体类型**：确认微信发送文件、语音、视频时是否也会触发相同错误，还是仅图片 CDN / `full_url` 存在该问题。
