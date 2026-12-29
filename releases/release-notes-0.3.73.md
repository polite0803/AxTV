# AxTV 0.3.73

- **列表显示样式（issue #35）**：设置 → 直播 →「列表样式」，三档：缩略 / 图标 / 详细，默认缩略（旧布局零变化）。
  - 缩略：纯文字，信息最密。
  - 图标：行首封面缩略图（无封面时用头像）。
  - 详细：大封面 + 标题 / 主播 / 房间号 / 平台 / 类型；抽屉宽度 360 → 540dp（图标 440dp），图和字段不再被压。
- 作用范围：直播间「当前队列 / 房间列表 / 本地收藏」三个抽屉，以及本地收藏 / 本地历史列表。
- 新增 `SettingsListStyleTest` 3 项、`LiveListStyleTest` 4 项，设置页计数测试同步更新。
- 版本号 `0.3.72 → 0.3.73`，`versionCode 98 → 99`。

门禁：`version`（OK 0.3.73）/ `unit`（676 项全过）/ `lint` / `build` / `release` 全过；`test` 949 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。真机复测未做（电视未连接）。
