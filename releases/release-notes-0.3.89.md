## v0.3.89（2026-12-30）

本版针对 issue #39 反馈的抖音直播间链接解析失败做了确定性修复。

### 修复
- **抖音链接解析兼容尾随点 webRid（issue #39）**：抖音自定义直播间链接存在尾随单点形态（如 `https://live.douyin.com/Xzh.2022.0323.`）。此前 `PlatformLinkResolver.cleanSegment()` 会因尾随点直接拒绝该段，导致链接被判为不支持并提示「直播加载失败 / 该房间暂时无法加载推流地址」；现放宽为仅拒绝前导点与 `..`（路径穿越防护保留），尾随单点保留并可正常解析/提取。配套离线单测覆盖完整链接与分享文案提取形态。

### 说明
- `Manjiang.l` 能进房但页面名称显示为“频道 1”的现象：从你提供的诊断看（`1.3.txt` 中本地历史已记录标题“瘦肚子瘦全身…”但 `a` 为空），进房接口拿到的主播昵称在该场景为空；本版未改该展示链路（需要再确认是接口字段缺失还是映射遗漏）。若你方便，可在升级后复现一次并贴新的诊断包，我继续定位。

### 验证
- Android 单元测试：`bash scripts/axtv-dev.sh unit`（726 项，0 失败）
- 核心层测试：`bash scripts/axtv-dev.sh test --rerun-tasks`（960 项，0 失败）
- Android Lint：`bash scripts/axtv-dev.sh lint`（通过）
- Release 构建：`bash scripts/axtv-dev.sh release`（通过）
