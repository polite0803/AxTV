# AxTV 0.3.74

- **抖音细分分类（issue #33）**：直播列表新增「抖音分类」页签。
  - 「游戏」下有 9 个二级分区：三角洲行动、王者荣耀、和平精英、无畏契约、英雄联盟、火影忍者手游、金铲铲之战、QQ飞车端游、穿越火线。
  - 分区 id 与 type 取证自 live.douyin.com 首页 SSR（2026-12-30），房间走 `partition/detail/room/v2` + `partition_type=1`。
  - 同步接入：直播间队列导入「抖音 · 分类…」、轮播列表编辑页「抖音分类」、轮播兜底来源 `DOUYIN_CATEGORY:<分区 id>`。
  - 抓取失败时回落内置证据表。
- 新增 `DouyinPartitionCatalogTest` 4 项。
- 版本号 `0.3.73 → 0.3.74`，`versionCode 99 → 100`。

门禁：`version` / `unit`（680 项全过）/ `lint` / `build` / `release` 全过；`test` 949 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：本机无法给分区接口加 a_bogus 签名（直连返回空体），二级分区房间列表需真机联网复测；分类 id / type 已用官方首页数据核对。
