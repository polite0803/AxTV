# AxTV 0.3.57

对应 [issue #31](https://github.com/polite0803/AxTV/issues/31) 的随机轮播修复：

- **随机轮播失效修复**：随机模式下失败记忆筛选此前固定按队列顺序扫描，把洗牌算出的下一间覆盖成顺序下一间；现沿洗牌顺序跳过已知坏房，随机与顺序两条路径分流。
- **轮播诊断补 `mode` 字段**：`CarouselDiag` 的 `start` / `step` 行增加 `mode=random|sequential`，便于按日志核对实际生效模式。
- 版本号 `0.3.56 → 0.3.57`，`versionCode 82 → 83`。

门禁：`version`（OK 0.3.57）/ `unit` / `lint` / `build` / `release` 全过；`test` 中 2 项网络环境失败（代理 7890），非代码缺陷。5 包 SHA-256 已复核，签名与既往一致可覆盖安装。真机复测待设备接入后补录。
