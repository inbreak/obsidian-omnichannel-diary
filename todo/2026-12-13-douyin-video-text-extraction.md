# 接入抖音视频链接文字内容提取能力

-   **记录日期**：2026-12-13
-   **当前状态**：构思中 / 待后续调研融合

## 1\. 想法描述

目前 `obsidian-omnichannel-diary` 还没有从**抖音**提取内容的能力。

希望实现的效果：

-   用户在任意已接入的聊天渠道发送一个抖音视频链接（如分享短链 `v.douyin.com/...` 或网页视频链接 `www.douyin.com/video/...`）；
-   插件自动识别为抖音链接，提取该视频对应的文字内容（例如视频文案、字幕或口播转写文本）及基础元信息；
-   按现有剪藏流程生成可读的 Markdown 笔记保存到本地 Obsidian Vault，并在当日日记和回执中正常关联。

## 2\. 已有基础

-   个人已有另一个专门用于提取抖音视频文字内容的项目；
-   后续有时间时，评估将该项目的核心提取能力移植或集成到当前项目中。

## 3\. 结合当前架构的初步接入点（备忘）

结合当前项目的执行链路，后续融合时大概率会涉及以下模块：

1.  **新增专用提取器**：参考 `src/core/xclip.js`（X）和 `src/core/xhsclip.js`（小红书），新增如 `src/core/douyinclip.js`，实现 `isDouyinUrl(url)` 和 `extractDouyin(url)`。
2.  **接入剪藏主调度**：在 `src/core/webclip.js` 的 `WebClipper.extract()` 前置分支中接入抖音提取器，输出标准的 `article` 结构（标题、作者、正文 Markdown、来源 URL、去重 `identityUrl` 等）。
3.  **剪藏分类与存储规则**：在 `src/core/clip-rules.js`（如归入 `social` 或新增分类）及 `src/core/web-platforms.js` 中配置域名识别与兜底策略。
4.  **单元测试**：参考 `tests/xhsclip.test.js` / `tests/xclip.test.js`，新增抖音 URL 识别、分享短链解析与正文组装的单元测试。

## 4\. 后续融合前需要确认的问题

-   现有抖音项目的技术栈是什么？（Node.js 可直接复用/内嵌，若是 Python 或依赖外部工具如 ffmpeg/Whisper，需要考虑与 Obsidian 插件打包及运行方式的衔接）
-   文字提取原理是什么？（解析页面接口文案/字幕，还是下载音视频后做语音转文字 ASR？）
-   是否依赖抖音登录态或反爬签名？（若需要，可评估是否复用本项目 `browserclip.js` 的隔离浏览器会话机制）
-   耗时与超时预算：`DiaryService` 和 `WebClipper` 默认有单条消息的剪藏时间预算（`webClipBudgetSeconds`），如果涉及音视频下载/转写需要评估超时策略。
