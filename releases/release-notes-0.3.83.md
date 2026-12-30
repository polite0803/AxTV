# AxTV 0.3.83

- **提示语可配置**：新增「提示语总开关」「提示语模式（倒计时 / 常显）」「提示语倒计时（3..30 秒，默认 6）」与四类分开关（操作 / 轮播 / 扩容 / 失败，默认全开）。
- **B 站风控细分**：playurl 阶段的 HTTP 403 不再误报风控，改为「播放地址已过期」并自动重取一次；-352 / -412 / -403 业务码与 view 阶段 403 仍按风控处理。
- 新增 `LiveNoticePolicyTest` 4 项、`SettingsDualScreenTest` 1 项、`BiliPlayFailureTest` 1 项；设置项计数 173 键 / 158 控件 / 156 规格 / 143 页面行。
- 版本号 `0.3.82 → 0.3.83`，`versionCode 108 → 109`。

门禁：`version` / `unit`（712 项全过）/ `lint` / `release` 全过；`test` 960 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：B 站自动重取在真实风控 / 过期场景下的成功率、提示语常显模式在电视上的观感需真机复测。
