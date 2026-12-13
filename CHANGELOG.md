# 更新记录 / Changelog

本文件记录 `dsh-web-link` 的版本变更。

## 1.0.2 (2026-12-13)

**变更**

- 新增 DSH 版本声明 `engines.dsh` 与 `dsh.compatibility.dsh`：`>=0.2.0-rc.1 <0.4.0-0`，支持 DSH 0.3.x。
- 功能代码无变更；仅补齐兼容性声明以便版本管理。

## 1.0.1 (2026-12-06)

首个发布到 npm registry 的版本。

**变更**

- 同步发布至 npm，插件市场可以读取并显示版本号。
- 补齐包元数据：`author`、`homepage`、`bugs`，以及显式的 `publishConfig`。
- `README.md` 与 `CHANGELOG.md` 纳入发布文件白名单。

**分发方式**

- GitHub：`https://github.com/jyz48prsbr-netizen/dsh-web-link`
- npm：`dsh-web-link`

功能代码与 1.0.0 完全一致，本版本只调整分发与元数据。

## 1.0.0 (2026-11-20)

首个版本。

- 在左侧栏增加入口，点击后通过 DSH 内置浏览器面板打开 chat.deepseek.com 网页版。
- 支持中英文界面（`locale/zh.json`、`locale/en.json`）。
