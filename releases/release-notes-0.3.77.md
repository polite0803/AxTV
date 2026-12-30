# AxTV 0.3.77

- **双画面新增「叠加小窗」（issue #36 第三版，视频1 的主辅叠加形态）**：主画面全屏，副画面 16:9 小窗浮在角落。
  - 小窗位置：左上 / 右上 / 左下 / 右下（默认右下），面板里循环切换。
  - 小窗带圆角细描边；弹幕、轮播、声音规则与分屏一致。
  - 布局三档循环：左右 → 上下 → 叠加小窗；设置页「双画面布局」同步新增该档。
  - 默认仍是左右，旧配置不受影响。
- 新增 `LiveDualPolicyTest` 1 项、`SettingsDualScreenTest` 1 项，布局解析补 `overlay`。
- 版本号 `0.3.76 → 0.3.77`，`versionCode 102 → 103`。

门禁：`version` / `unit`（686 项全过）/ `lint` / `build` / `release` 全过；`test` 954 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：小窗在电视上的观感与两路播放并发稳定性需真机复测；小窗尺寸（屏宽 34%）暂不可调。
