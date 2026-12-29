# AxTV 0.3.68

- **单次刷新数量控件（issue #33）**：设置 → 直播新增「单次刷新数量」（默认 / 固定 / 随机）与「目标数量」（10–200，默认 40）。默认沿用内置口径零影响；固定按目标条数拉取；随机每次在 10 到目标条数之间随机。作用于抖音推荐流与分区页（热门 / 游戏 / 娱乐），分区页 15 条一页、最多 5 页。
- 新增单测：`LiveRefreshCountPolicyTest` 4 项、`SettingsLiveRefreshCountTest` 3 项；设置页规格计数测试同步更新。
- 版本号 `0.3.67 → 0.3.68`，`versionCode 93 → 94`。

门禁：`version`（OK 0.3.68）/ `unit`（651 项全过）/ `lint` / `build` / `release` 全过；`test` 944 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。真机复测未做（电视未连接）。
