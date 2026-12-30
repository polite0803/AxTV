# AxTV 0.3.86

本地收藏专项（issue #36）：刷新提速 + 提示常驻 + 轮播状态统一。

## 修复 / 优化

- **开播状态刷新提速**：并发 3→10、单条超时 20s→8s、单批上限 40→120；手动刷新会按批连续刷完整个列表，不再停在 `40/40`。
- **刷新提示常驻**：新增设置「本地收藏刷新提示常驻」（默认开，设置 → 直播）；开启时刷新结果提示会保留，重进页面仍可见。
- **轮播状态统一**：退出轮播时同步页面状态与设置总开关，避免“提示已退出（设置总开关已关）”但倒计时仍继续。
- **倒计时显示**：直播间底栏轮播倒计时改为 `m分ss秒`（如 `1分24秒`），避免误读。

## 验证

- Android 单元测试：`bash scripts/axtv-dev.sh unit` 通过（BUILD SUCCESSFUL）。
- 核心层测试：`bash scripts/axtv-dev.sh test` 960 tests completed，1 failed（仅已知环境基线 `PanelSelfCheckTest.httpProbeReportsReachableForAListeningServer`）。
- Android Lint：`bash scripts/axtv-dev.sh lint` 通过（BUILD SUCCESSFUL）。
