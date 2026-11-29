# Lucent

Lucent 是一款面向 Android 的简体中文**云端大模型对话与资料驱动创作客户端**。应用本身不包含端侧模型，所有对话生成、思考过程输出与接口探测均直连用户自行配置的云端大模型 API（BYOK）；设备本地仅负责保存笔记本、来源文档、对话记录、API 方案与界面设置，不提供自有后端、账号体系或云端同步。

> 界面与文案以简体中文为主。项目版本号由 [app/build.gradle.kts](app/build.gradle.kts) 中的 `MARKETING_VERSION` 与 [LucentBuild.kt](app/src/main/java/com/lucent/app/LucentBuild.kt) 中的 `LucentBuild.VERSION` 保持一致。

## 核心功能

### 1. 笔记本管理

- 支持创建、重命名、删除和长按拖动排序笔记本（重命名与排序均采用字段级 SQL 更新，避免误写无关字段）。
- 每个笔记本独立保存各自的来源文档、对话历史、所选 API 方案与模型、思考强度档位、自定义提示词和上下文历史轮数。
- 主页卡片在标题旁显示最近修改时间（`时:分 · 月日`）；存在来源文档时在标题行显示绿点标识。修改时间仅在发送/编辑/重新生成/删除消息、导入/更换/移除来源文档、修改对话设置或重命名时更新，纯浏览与切页不触发更新。

### 2. 云端 API 对话与原著分支扩写

- **资料驱动对话与分支扩写**：内置提示词体系（[NovelPromptBuilder.kt](app/src/main/java/com/lucent/app/data/NovelPromptBuilder.kt)）面向基于导入原著资料（`full_book`）的情节分支介入与即时小说正文扩写——将原著、当前分支与本轮输入分层约束，依托原著的句段附带切片引用标签（`〔S：X-Y〕`），点击角标可直接跳转到对应来源切片；未导入来源文档时也可直接进行云端对话与创作。
- **按笔记本定制对话参数**：每个笔记本可在「对话设置」中填写补充系统提示词，并调节上下文携带的历史轮数（1–20 轮，默认 10 轮）。
- **流式阅读与消息操作**：
  - 支持 SSE 流式输出与动态速率追平（`StreamPacer`），生成期间不自动抢占滚动位置，提供右侧快速滚动胶囊、回到底部按钮与历史记录快速跳转面板。
  - 思考过程固定在 `220.dp` 小窗内滚动查看（不提供全屏展开），展开与滚动状态仅保留在当前笔记本访问内，不持久化自动展开。
  - 每条回答展示统计信息（首字耗时、生成耗时、缓存命中与输入 Token、正文字数、时间戳），支持复制、编辑提问重发、编辑回答、重新生成、删除及撤销删除。
- **后台生成保护**：云端生成期间由 [ChatGenerationService.kt](app/src/main/java/com/lucent/app/chat/ChatGenerationService.kt)（`dataSync` 前台服务）与常驻通知保护，切换页面或划掉 Activity 不会主动中断当前请求，可在通知栏一键停止全部生成；生成结束后自动结束前台服务。

### 3. 来源文档导入与双视图阅读

- 每个笔记本可维护一份本地来源文档，支持导入 `.txt`、`.doc`（OLE 复合文档）和 `.docx`（单文件上限 32 MiB），在设备本地解析转换为 Markdown，并自动按章节与约 500 字切片建立带版本号的索引（`〔CHx〕` / `〔S：X-Y〕`）。
- 提供**文档阅读**与**模型看到的资料（切片原文预览）**两种视图：
  - 支持长按选词复制与右侧快速滚动胶囊；两页左上角共用章节浮窗（`SourceChapterBadge`）。
  - 文档阅读页右下角集中提供文档更换/移除菜单与视图切换按钮；模型原文页左下角展示资料标题与统计信息浮窗。
  - 两种视图每次切换均按当前章节/切片锚点对齐起点（不跨排版复用像素偏移）；直接退出重开则恢复当前子页位置。

### 4. 多协议 BYOK 配置、思考强度与诊断

- **多协议与无限方案**：支持 OpenAI 兼容（`chat/completions`）、Anthropic（`messages`）、Google（`streamGenerateContent?alt=sse`）及自定义直连地址；方案数量不设上限，同一非空 API 密钥不可重复保存（冲突时提示已有方案名称）。
- **方案管理与 TXT 导入导出**：
  - 方案卡每 10 个一页，支持卡片区内左右翻页、当前页长按手柄拖动排序及按名称搜索；未保存的草稿在切换、新增或导入导出前受保护。
  - 全部方案可导出为明文 TXT，也支持从 TXT **合并**或**覆盖**导入：合并模式会先合并文件内同密钥方案的模型并去重，若与现有方案密钥冲突则弹窗提示并跳过冲突项，不改写已有方案；覆盖模式会替换现有全部方案。
- **模型目录与测试解耦**：
  - API 配置页仅维护方案信息与可用模型列表（支持在线拉取与手动增删）；点选可用模型行将其设为临时测试模型，再次点选取消，长按模型卡片复制完整模型名称。实际对话模型在对话页的「模型选择」弹窗中按笔记本独立选择（支持搜索）。
  - 「测试连接」选中模型时发送 `hello world` 验证真实生成（使用模型默认思考设置，不携带聊天档位）；未选模型时仅做配置探测（标准协议 `GET` 模型列表、自定义地址 `HEAD` 探测），不会将配置探测成功误报为生成成功，也不会隐式保存草稿。
  - 请求失败统一显示「一句状态分析 + 脱敏后的原始数据」（状态行、Request ID、响应头、响应体原文或异常堆栈），并支持一键复制完整诊断内容。
- **思考强度映射（`自动 / 极速 / 标准 / 深度 / 极致`）**：
  - 覆盖当前在用的主流模型家族（GPT-5.5+、Claude 4.5+、Gemini 2.5/3.x/4、DeepSeek V4、Qwen 3.5–3.8 / plus / flash、GLM-5.2/5.3、Grok 4.5–4.7、Kimi K3、MiniMax M3.1、MiMo v2.6、Muse Spark 1.3 等），支持中转站前缀/标签清洗、中转站 OpenAI 兼容适配以及拉取目录时按端点动态刷新能力信息；「自动」档不下发思考覆盖参数。
- **全局 User-Agent**：支持默认、`SillyTavern (node-fetch)` 预设或自定义 User-Agent。

### 5. 主题、背景与排版定制

- **主题与色彩**：支持跟随系统、浅色、深色、纯白模式、多套莫奈风格浅/深色主题，以及 Android 12+ 系统动态取色（动态取色与纯白模式互斥，开启时锁定主题与背景配色）。
- **背景与动效**：采用 Haze 毛玻璃前景卡片与流体弥散背景，提供多组调色盘及自动循环/随机模式，支持关闭背景动画。
- **字体与排版范围**：支持导入 `.ttf` / `.otf` / `.ttc` 自定义字体（最多 12 套、单文件上限 32 MiB），可调节字号、行距、字距与段间距，并切换排版作用于「全局」或「仅文本（回答 Markdown、用户气泡、思考正文、文档与模型原文）」。

## 技术栈与运行环境

| 项目 | 当前配置 |
| --- | --- |
| 语言与 UI | Kotlin `2.2.10`、Jetpack Compose（BOM `2026.04.01`）、Material 3、Haze `1.7.2` |
| 本地存储 | Room `2.8.4`（KSP 导出 schema，数据库版本 37）、DataStore Preferences `1.1.7` |
| 网络层 | OkHttp `4.12.0` + 自研 SSE 流式解析与多协议请求封装 |
| 构建链 | Gradle `9.8.1`、AGP `9.1.1`、KSP `2.2.10-2.0.2`、JVM 17 目标字节码 |
| Android 规格 | `minSdk 28`（Android 9+）、`compileSdk 36`、`targetSdk 36`、ABI：`arm64-v8a` / `x86_64`、语言资源：`zh` |
| 启动优化 | `androidx.profileinstaller` `1.4.1` + `baselineprofile` 模块 |

## 数据存储与权限

- **本地数据存储**：笔记、来源文档、对话记录保存在 Room 数据库（`lucent.db`）；API 方案、主题、字体与偏好保存在 DataStore / SharedPreferences 及应用私有文件目录。应用配置了 `android:allowBackup="false"`，且当前**不对数据库内容或本地保存的 API 密钥做额外加密**。
- **声明权限**：
  - `INTERNET`：向用户配置的云端大模型 API / 中转站发起网络请求。
  - `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC`：云端流式生成期间通过前台服务保活，避免切后台或划掉 Activity 立即中断生成。
  - `POST_NOTIFICATIONS`：展示生成中的前台通知及「停止全部」快捷操作。
  - `VIBRATE`：按钮与手势的轻量触感反馈。

## 主副双包（同机双开）

每次构建会产出两份代码相同、仅包名与应用名不同的 APK，可在同一台设备上同时安装且本地数据完全独立：

| 变体 | `applicationId` | 应用名 | 构建参数 |
| --- | --- | --- | --- |
| 主版本 | `com.jiaying.yuan.lucentapp` | `Lucent` | 默认 |
| 副版本 | `com.jiaying.yuan.lucentapp.secondary` | `Lucent 副` | `-PlucentSecondary=true` |

需要迁移 API 方案时，可通过设置内 API 配置页的 TXT 导出/导入完成。

## 本地开发与验证

> 本地开发用于源码静态门禁、编译、JVM 单元测试与 Lint；APK 打包与云端模拟器插桩测试统一交给 GitHub Actions。Windows 环境将下方命令中的 `./gradlew` 替换为 `./gradlew.bat`、`python3` 替换为 `python` 即可。

### 常用命令

```bash
# 1. Python 工具自测与静态/设计规范门禁（支持 quick / logic / full 三档）
python3 -m unittest discover -s tools/tests -v
python3 tools/verify.py quick

# 2. 修改 tools/i18n/catalog.py 后重新生成 I18n.kt
python3 tools/i18n/gen_i18n.py

# 3. Kotlin 编译、JVM 单元测试与 Lint
./gradlew :app:compileDebugKotlin :app:compileReleaseKotlin
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
./gradlew :app:compileDebugAndroidTestKotlin :baselineprofile:compileDebugKotlin
```

## CI 与发布流程

仓库通过 `.github/workflows/` 下的三条工作流完成自动化校验、预览包更新与正式发布：

- **[check.yml](.github/workflows/check.yml)**（push / PR 到 `main`、手动触发）：
  - `source-hygiene`：运行 Python 工具测试、`tools/verify.py quick` 与 `I18n.kt` 生成一致性校验。
  - `android-jvm-check`：执行 Debug/Release 编译、双变体 JVM 单测、双变体 Lint、`androidTest` 与 `baselineprofile` 编译及 KSP schema 生成。
  - `android-device-check`：在云端 Android 模拟器（API 33 与 API 35）执行 `:app:connectedDebugAndroidTest` 插桩测试。
- **[build-apk.yml](.github/workflows/build-apk.yml)**（push 到 `main`、手动触发或供正式发布复用）：
  - 分别构建主包与副包 Release APK，使用 `apksigner` / `aapt2` 校验签名与包名隔离，待同提交的 `check` 工作流全部通过后自动更新 `preview` 预发布。
  - 优先使用仓库 Secrets 正式签名；未配置时自动回退到仓库内的 `debug.keystore`，并在产物名中标明 `-debugsigned`。
- **[release.yml](.github/workflows/release.yml)**（手动触发）：
  - 校验发布说明格式与目标提交的 `check` 绿灯，强制要求正式签名（拒绝调试签名回退），生成并挂载主/副双包到 GitHub Release（默认创建草稿）。

### 正式签名 Secrets 配置

在仓库 **Settings → Secrets and variables → Actions** 中配置以下 Secrets：

- `LUCENT_KEYSTORE_BASE64`：专用签名 keystore 的 Base64 内容。
- `LUCENT_KEYSTORE_PASSWORD`：keystore 密码。
- `LUCENT_KEY_ALIAS`：可选，密钥别名，默认 `lucent`。
- `LUCENT_KEY_PASSWORD`：可选，密钥密码，默认与 keystore 密码相同。

> 若配置不完整（仅配其一），工作流会直接报错而不会静默回退。请长期妥善备份同一专用签名密钥；从调试签名切换到正式签名无法直接覆盖安装，需先迁移本地数据。切勿将正式 keystore 或密码提交到仓库。

## 项目结构

```text
app/
  src/main/java/com/lucent/app/
    chat/         会话管理、流式写入队列、前台生成服务与超时守卫
    data/         Room 数据层、文档导入与切片索引、提示词构造、API 方案与思考能力映射
    network/      OkHttp/SSE 客户端、多协议端点构造、连接探测、诊断脱敏与失败格式化
    ui/           Compose 页面、阅读器、流式渲染、毛玻璃背景、手势与设置页
    i18n/         由 tools/i18n/gen_i18n.py 生成的集中文案定义（I18n.kt）
  src/test/       JVM 单元测试
  src/androidTest/ Compose UI 与 Room 迁移插桩测试
  schemas/        Room 导出数据库 Schema 历史
baselineprofile/  Macrobenchmark 启动基线画像模块
tools/            静态门禁、设计规范审计、文案生成脚本与 Python 契约测试
.github/workflows/ CI 检查、预览双包构建与正式发布工作流
```

更多工程记录见：
- [NOTEBOOK_STATE.md](NOTEBOOK_STATE.md)：各页面状态契约、后台生成边界与阶段验证记录。
- [BUG_AUDIT.md](BUG_AUDIT.md)：历史问题审计与修复记录。
- [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)：第三方开源组件声明与许可证全文。

## 当前边界

- **强依赖云端模型 API**：应用无内置端侧模型，无法离线生成内容；请求成功率、响应速度和可用能力受所选服务商或中转站的协议实现与网络状况影响。
- **单设备本地存储**：不包含账号、云同步与多人协作；本地数据库、API 密钥及导出的 TXT 方案备份均为明文存储，请自行妥善保管设备与备份文件。
- **后台执行限制**：Android 系统与各厂商 ROM 仍可能回收后台进程或限制前台服务时长；进程被杀后无法断点续传内存中中断的 SSE 流。
- **自动化测试边界**：真机视觉观感、动画与手势手感、厂商 ROM 后台策略及真实第三方模型端点行为需在实机验证，不能完全由静态检查与云端模拟器覆盖。

## 许可与第三方声明

Lucent 自有代码的许可边界以仓库当前配置为准；项目使用的第三方开源组件、Androidify `ScaleIndication` 改编来源及 Apache License 2.0 全文见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。Androidify 改编源码本身保留了原始许可证头，构建产物中亦包含对应 license 资源。
