# AxTV 0.3.63

对应 [issue #32](https://github.com/polite0803/AxTV/issues/32) 真机复测暴露的「定时打开页遥控器点不动」问题：

- **确认键恢复**：定时打开页以前会无差别吞掉所有按键的 KeyUp，Compose 按钮因此收不到自己的 KeyUp，「添加定时 / 确认添加 / 取消 / 顶栏按钮」用遥控器确认键全部没反应。现改为只吞页面自己处理过的键（新增 `ScheduledKeyGate`），其余按键放行给按钮。
- **焦点可见**：日期 / 时 / 分 / 重复 四个格子现在可以获得焦点，进页焦点落在「日期」，↑↓ 逐项切换（有焦点环）、←→ 改值；不再依赖看不见的内部计数。
- **进页焦点更稳**：目标选择列表与添加页面各多等一帧再请求焦点，冷启动进页时不会把焦点留在顶栏。
- 新增 `ScheduledOpenScreenLogicTest` 2 项锁定按键放行规则，该类共 7 项。
- 版本号 `0.3.62 → 0.3.63`，`versionCode 88 → 89`。

门禁：`version`（OK 0.3.63）/ `unit` / `lint` / `build` / `release` 全过；`test` 937 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。真机（极米 TV / Android 9 / armeabi-v7a）实测：遥控器中键可完成「添加定时 → 选目标 → 设时间 → 确认添加」全流程；焦点落在「日期」且焦点环可见；`dumpsys alarm` 可见 `SCHEDULED_OPEN_ALARM` 的 RTC_WAKEUP 精确闹钟；退桌面后到点（14:15:00）准点投递高优先级通知并 3 秒内拉起 App 进入目标直播间；进程被 force-stop 后由冷启动兜底补触发过期条目。电视 STR 待机下 RTC 唤醒由固件决定，恢复运行后立即补触发。
