# AxTV 0.3.87

B 站 `-352/-412` 风控细分 + 核心层测试夹具修复（issue #36）。

## 修复 / 优化

- **B 站风控细分**：`-352` 提示“请求被拦截，请稍后重试；若反复出现可登录 B 站后再试”；`-412` 提示“请求过于频繁/预检失败，请稍等几分钟再试，不要连续刷新”。播放页、列表/详情页同步生效；终态失败语义与 `playurl` 403→地址过期的既有细分不变。
- **测试全绿**：修复 `PanelSelfCheckTest` 假 HTTP 服务端在 Windows 上未读请求即关闭导致 RST 的夹具缺陷，核心层 960 项恢复 0 失败。

## 验证

- `version`：OK（0.3.87，versionCode 113）
- `unit`：726 项 0 失败
- `test`：960 项 0 失败（`--rerun-tasks` 连续多次确认）
- `lint` / `release`：BUILD SUCCESSFUL；5 个 ABI APK 校验 `versionCode=113 / versionName=0.3.87`，证书 SHA-256 `cb4f6fae…c8a52c6f87` 与上版一致。
