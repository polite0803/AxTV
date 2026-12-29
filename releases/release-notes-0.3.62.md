# AxTV 0.3.62

对应 [issue #32](https://github.com/polite0803/AxTV/issues/32) 的「定时打开没办法使用」修复：

- **改用系统闹钟调度**：新增 `AlarmManager.setExactAndAllowWhileIdle`（RTC_WAKEUP）排下一个到期点，由 `ScheduledOpenAlarmReceiver` 接收触发并自动重排。进程被杀、前台服务被 OEM 清理、设备息屏待机时仍能到点唤醒，不再依赖 30 秒轮询存活。
- **全屏提醒修复**：旧的全屏 Intent 通知发在 `IMPORTANCE_LOW` 渠道上不会弹出；现改为 `IMPORTANCE_HIGH` 提醒渠道 + 统一 `ScheduledOpenTrigger`，到点弹横幅 / 全屏并尝试直接打开。
- **权限补齐**：清单声明 `SCHEDULE_EXACT_ALARM`（未授予时自动退回非精确闹钟，不崩）与 `USE_FULL_SCREEN_INTENT`；Android 13+ 启动时请求通知权限；定时页在精确定时未授权时给出提示。
- **省电**：前台服务去掉常驻 `PARTIAL_WAKE_LOCK`，只保留常驻通知与 30 秒兜底。
- 新增 `ScheduledOpenAlarmTest`（5 项）。版本号 `0.3.61 → 0.3.62`，`versionCode 87 → 88`。

门禁：`version`（OK 0.3.62）/ `unit` / `lint` / `build` / `release` 全过；`test` 937 项中 1 项已知网络环境基线失败（`PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`），首次跑另有一项小红书实时接口波动失败、复跑通过。5 包 SHA-256 已复核，aapt2 已核实权限与闹钟接收器已打进包；真机复测待设备接入后补录（息屏 / 杀进程 / 重启后到点）。
