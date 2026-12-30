# AxTV 0.3.76

- **副画面弹幕（issue #36 第二版）**：抖音副画面接入同一套弹幕通道。
  - 副画面底部半透明弹幕区，显示最近 4 条聊天；换台 / 轮播切间自动重订阅。
  - 双画面面板新增「副画面弹幕：开 / 关」（默认开）。
  - 第三方平台副画面暂未接弹幕。
- 核心层 `SettingsDualScreenTest` 新增 1 项。
- 版本号 `0.3.75 → 0.3.76`，`versionCode 101 → 102`。

门禁：`version` / `unit`（685 项全过）/ `lint` / `build` / `release` 全过；`test` 953 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：副画面弹幕在真机的订阅与密度（电视未连接）；列表式 4 条为第一版形态，滚动弹幕样式留待后续。
