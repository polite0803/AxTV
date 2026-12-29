# AxTV 0.3.69

- **加载失败先自动刷新 N 次，再换台（issue #33）**：设置 → 直播新增「失败重试次数」（0–20，默认 0 = 关闭）。打开后加载失败会先自动刷新恢复（提示「自动刷新恢复中 2/3」），次数用完仍失败才按「失败自动换台」规则跳下一间；重试次数按房间计，出画后清零。默认关闭，行为不变。
- 新增 `LiveLoadRetryPolicyTest` 4 项与核心层设置默认值测试 1 项。
- 版本号 `0.3.68 → 0.3.69`，`versionCode 94 → 95`。

门禁：`version`（OK 0.3.69）/ `unit`（655 项全过）/ `lint` / `build` / `release` 全过；`test` 945 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。真机复测未做（电视未连接）。
