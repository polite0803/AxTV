# AxTV 开发环境约定（Agent 必读）

## 唯一真相：本机工作区

项目源码就是当前工作目录 `D:\OneManager\AxTV`（Git Bash 路径 `/d/OneManager/AxTV`），**直接在本机读写、构建、测试**。
所有操作直接在本机完成，不使用远程连接。

> `android/` 与 `refactor/` 在本仓库 `.gitignore` 中（仓库对外只发布安装包与文档），
> 所以 `git status` 默认看不到源码改动，这是正常的。

## 环境

- **JDK 17**：与 CI 一致；`JAVA_HOME` 或脚本自动探测到的 JDK 必须实际生效 17。
- **Android SDK**：`C:\Users\polit\AppData\Local\Android\Sdk`（`ANDROID_HOME` / `ANDROID_SDK_ROOT`）；
  `android/local.properties` 的 `sdk.dir` 指向本机 SDK。
- **adb**：SDK `platform-tools/adb.exe`。

## 统一入口

`scripts/axtv-dev.sh`（Git Bash 执行，自动定位项目根并钉死 JDK 17 / SDK）：

    bash scripts/axtv-dev.sh <cmd>

子命令：`env / test / unit / lint / build / release / clean / adb / connect <IP> / logcat / sh / version`。
`sh '<批量命令>'` 供 Agent 在单次会话内做多文件读写与校验。

- `test`：核心层 JUnit 5（`refactor :tests:test`）。已知基线有 1 项受网络环境影响的失败
  `PanelSelfCheckTest.httpProbeReportsReachableForAListeningSe...`，判断是否回归时以其余用例为准。
- `unit`：Android 单元测试（`:app:testDebugUnitTest`）。
- `lint`：Android Lint（`:app:lintDebug`，`abortOnError = true`）。
- `build` / `release`：debug / release APK。

也可以直接进子目录跑 Gradle（Git Bash 下用 `./gradlew.bat`）：

    cd refactor && ./gradlew.bat :tests:test --offline
    cd android  && ./gradlew.bat :app:testDebugUnitTest --offline

## 规则

1. 文件读写、搜索、重构、构建、测试、adb 一律在本机完成，不走远程。
2. 新增/修改设置项时同步更新相关覆盖性测试计数（如 `SettingsPageSpecTest`、
   `SettingsLayoutOrderTest`、`SettingsKeyMappingTest`）。
3. 新增功能前后端都要有离线单测，默认关 / 零影响、可回退；UI 面向遥控器焦点操作。
4. git 正常使用：只读查看与常规提交照常；`reset --hard` / `push --force` / `rebase` /
   `stash` / `--no-verify` 等破坏性操作须先列风险并确认。
5. 所有输出使用简体中文；先给结论，再给步骤或理由。
6. **项目文档必须处于 Obsidian 知识库中**（见下方「Obsidian 知识库（项目文档唯一归属）」）。

<!-- obsidian-kb:start -->
## Obsidian 知识库（项目文档唯一归属）

项目文档（`AGENTS.md`、`README.md`、`CHANGELOG.md`、`NOTICE.md`、`docs/**/*.md`）**必须同步存在于
Obsidian vault 的 `02 项目/项目工作区/AxTV-5b7e13d9/`**（本机路径
`E:\Agent\智能体\02 项目\项目工作区\AxTV-5b7e13d9\`）。只改仓库文档、不同步 vault ＝ 文档工作未完成。

- 访问方式：Obsidian MCP 连接器（配置名 `obsidian`，vault `E:\Agent\智能体`）；连接器未加载时，
  直接读写上述 vault 文件系统路径，效果等价。
- 同步规则：
  1. 仓库文档是正文来源，vault 镜像保留原有 frontmatter / `obsidian-kb-related` / `obsidian-kb-nav` 块，
     只替换正文；
  2. 新增文档要在 vault 建对应笔记（frontmatter + 正文），并挂进 `01 Docs.md`、`_导航/docs.md`（或
     `_导航/docs_probe.md`）与对应「文档主题 · …」MOC；
  3. vault 的导航 / MOC 结构由 vault 维护，不要反向用 vault 覆盖仓库正文；
  4. 改完文档后运行 `node scripts/vault-sync.js --check` 确认仓库与 vault 镜像一致。
- 索引入口：
  - [[02 项目/项目工作区/AxTV-5b7e13d9/00 AGENTS]]
  - [[02 项目/项目工作区/AxTV-5b7e13d9/01 Docs]]
  - [[00 索引/项目工作区]]

<!-- obsidian-kb:end -->
