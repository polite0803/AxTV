# AxTV 0.3.70

- **队列跨平台 / 跨分类页批量导入（issue #33）**：直播间「当前队列」抽屉新增「＋ 导入其他页面到队列」。可选抖音热门 / 游戏 / 娱乐、虎牙 / 斗鱼热门、快手热门、虎牙 / 斗鱼分类（二级选择）、本地收藏、房间列表；导入时追加到队尾、已有房间自动跳过，提示新增数量。合并后的队列只在本次进房会话生效，换台保留、离开直播板块清空。
- 新增 `LiveQueueExtendPolicyTest` 4 项。
- 版本号 `0.3.69 → 0.3.70`，`versionCode 95 → 96`。

门禁：`version`（OK 0.3.70）/ `unit`（659 项全过）/ `lint` / `build` / `release` 全过；`test` 945 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。真机复测未做（电视未连接）。
