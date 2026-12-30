# AxTV 0.3.78

- **叠加小窗尺寸三档（issue #36）**：双画面面板新增「小窗尺寸」：小 / 中 / 大循环。
  - 屏宽比例 24% / 34%（默认）/ 46%，切换即时生效，不重新取流；值持久化。
  - 仅「叠加小窗」布局显示该行。
- 新增 `LiveDualPolicyTest` 1 项、`SettingsDualScreenTest` 1 项。
- 版本号 `0.3.77 → 0.3.78`，`versionCode 103 → 104`。

门禁：`version` / `unit`（687 项全过）/ `lint` / `build` / `release` 全过；`test` 955 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：三档小窗在电视上的实际观感需真机复测。
