# AxTV 0.3.72

- **轮播列表编辑页（issue #34）**：本地收藏 →「轮播设置」→「编辑轮播列表」。
  - 队列 = 当前轮播范围（勾选集合，或筛选 / 搜索后的可见直播间）。
  - 每条可「上移 / 下移 / 移出」；批量可「全选全部直播间 / 只留已开播 / 移出未开播 / 清空」。
  - 从平台页面整页导入：抖音推荐 / 热门、虎牙 / 斗鱼 / 快手 / 小红书热门，以及虎牙 / 斗鱼二级分类（前 24 个）；只收正在直播的房间。
  - 编辑后的顺序与列表页「手动排序」共用；轮播次序按该顺序走。
- 新增 `LocalCarouselEditPolicyTest` 8 项。
- 版本号 `0.3.71 → 0.3.72`，`versionCode 97 → 98`。

门禁：`version` / `unit` / `lint` / `build` / `release` 全过；`test` 946 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。真机复测未做（电视未连接）。
