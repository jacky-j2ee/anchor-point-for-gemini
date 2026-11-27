# Privacy Policy — Anchor Point for Gemini

**Last updated:** November 26, 2026

## English

### 1. Overview
**Anchor Point for Gemini** is an independent browser extension designed to provide timeline navigation, hover previews, local bookmarks, and quick search for long conversations on `https://gemini.google.com`. We respect your privacy and built this extension on a **100% local-first** architecture.

### 2. Data Collection & Transmission
- **Zero external servers:** This extension does **not** transmit, upload, sell, or share any of your conversations, prompts, responses, bookmarks, browsing history, or personal identifiers to any remote server or third party.
- **Zero analytics or tracking:** We do not embed Google Analytics, telemetry SDKs, advertising scripts, or remote code execution.

### 3. Local Storage Usage
To provide instant outline previews, bookmarks, custom aliases, and user preferences across page reloads, the extension stores the following data **exclusively on your device** via the browser's `chrome.storage.local` API:
- **User preferences:** Extension enabled state, left/right dock side, and UI language preference.
- **Bookmarks & custom aliases:** Bookmarked turn fingerprints and optional short aliases created by you.
- **Conversation index cache:** Truncated plain-text snippets (up to 120 characters for prompts and 160 characters for responses) of conversations you visit, subject to an automatic LRU cap (default 200 conversations; bookmarked conversations are preserved).

### 4. Permissions Explanation
- `storage`: Used solely to persist your preferences, bookmarks, custom aliases, and truncated local conversation index in `chrome.storage.local`.
- Host access (`https://gemini.google.com/*`): Used solely to read conversation turn DOM elements locally on the page in order to render the timeline ruler, hover cards, and jump targets.

### 5. User Control & Data Deletion
You have full control over all locally stored data at any time:
- Clear the local conversation index cache (while keeping bookmarks) from the extension popup with one click.
- Export or import your bookmarks as a local JSON file.
- Uninstalling the extension permanently removes all data stored by the extension from your browser.

### 6. Disclaimer
**Anchor Point for Gemini** is an independent third-party utility and is not affiliated with, endorsed by, or officially connected to Google LLC or Google Gemini.

### 7. Contact
If you have questions about this Privacy Policy, please open an issue in our public support repository:
https://github.com/jacky-j2ee/anchor-point-for-gemini/issues

---

## 简体中文

### 1. 概述
**Anchor Point for Gemini** 是一款独立的第三方浏览器扩展，旨在为 `https://gemini.google.com` 的超长对话提供侧边时间轴刻度导航、悬浮摘要预览、本地书签别名与目录搜索。本插件严格遵循 **100% 纯本地运行** 原则。

### 2. 数据收集与传输
- **零远程服务器传输**：本插件**不会**收集、上传、出售或向任何第三方传输你的对话内容、提问、回答、书签、浏览记录或任何个人身份信息。
- **零追踪与零广告**：本插件不包含任何埋点统计、广告代码或远程脚本加载。

### 3. 本地存储说明
为了在刷新页面或重新打开长对话时保留书签与历史目录预览，插件仅通过浏览器内置的 `chrome.storage.local` 接口将以下数据**保存在你的本机浏览器中**：
- **偏好设置**：启用状态、刻度尺左右停靠位置与界面语言。
- **书签与自定义别名**：你手动收藏的轮次指纹与自定义短标题。
- **精简会话目录缓存**：截断后的纯文本摘要（单条提问 ≤ 120 字、回答 ≤ 160 字），并内置自动 LRU 容量上限保护（默认保留最近 200 个会话，含书签会话免淘汰）。

### 4. 权限说明
- `storage` 权限：仅用于在本地保存插件设置、书签别名与会话目录索引。
- 站点访问权限（`https://gemini.google.com/*`）：仅用于在 Gemini 网页本地读取当前对话轮次节点，以渲染时间轴刻度、摘要预览与实现页面内平滑跳转。

### 5. 用户控制与数据删除
你可以随时完全掌控本地数据：
- 在扩展弹窗中一键清理目录缓存（保留已收藏书签与别名）。
- 支持将书签导出为本地 JSON 文件备份或重新导入。
- 卸载本插件时，浏览器会自动彻底清除所有本地存储数据。

### 6. 免责声明
**Anchor Point for Gemini** 为独立第三方效率工具，与 Google LLC 或 Google Gemini 无官方隶属或背书关系。

### 7. 联系方式
如对本隐私政策有任何疑问，请通过公开支持仓库的 Issues 页面联系开发者：
https://github.com/jacky-j2ee/anchor-point-for-gemini/issues
