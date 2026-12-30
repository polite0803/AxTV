# AxTV 0.3.85

- **轮播本轮去重**：新增 `CarouselRepeatPolicy`，顺序 / 随机模式一圈内不重复、播完一圈再开新圈；已播集合跨换房保留。副画面轮播同步去重。
- **队列条目元数据补全**：合并本地收藏 / 观看历史 / 页面缓存 / 当前房间，补齐标题、主播、封面与平台；无标题时也显示房间号与平台，不再只剩裸号。
- 新增 `CarouselRepeatPolicyTest` 6 项、`LiveDualPolicyTest` 1 项、`LiveQueueMetaResolverTest` 3 项；无新增设置项（计数不变）。
- 版本号 `0.3.84 → 0.3.85`，`versionCode 110 → 111`。

门禁：`version` / `unit`（724 项全过）/ `lint` / `release` 全过；`test` 960 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：1 秒间隔轮播下重复率的实际下降幅度、B 站首页重复视频是否仍有（后者属分区推荐源策略，未在本版改动）。
