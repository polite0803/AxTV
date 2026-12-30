# AxTV 0.3.84

- **控件专项（issue #36）**：
  - 修复扩容面板按键穿透：`extendOpen` 纳入 `dispatchLiveKey` 拦截，面板打开时方向键只归面板，不再换台 / 适应铺满。
  - 面板焦点隔离：扩容 / 双画面面板打开时下层底栏不参与焦点竞争，BACK 与关闭按钮显式交回画面层焦点。
  - 修正数字输入弹窗单位：「单次刷新目标数量」等弹窗不再误写「输入秒数 / 当前 40 秒」，按数量 / 次数 / 秒分别显示。
- 新增 `SettingsCustomInputHintTest` 2 项；无新增设置项（计数不变）。
- 版本号 `0.3.83 → 0.3.84`，`versionCode 109 → 110`。

门禁：`version` / `unit`（714 项全过）/ `lint` / `release` 全过；`test` 960 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
未验证：真机遥控器在扩容面板 / 双画面面板里的焦点移动与实际可达性，仍需电视复测。
