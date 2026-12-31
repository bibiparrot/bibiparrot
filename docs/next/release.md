# 保留 v0.2.0 发布要求，并验证新能力

[产品方案](README.md) · [实现细节](implementation.md) · [验收用例](acceptance.md)

**发布基线**　[公开版本 v0.2.0](https://github.com/bibiparrot/bibiparrot/releases/tag/v0.2.0) 与[成功的 Actions 运行](https://github.com/bibiparrot/bibiparrot/actions/runs/37214099828)对应提交 [ca593a7](https://github.com/bibiparrot/bibiparrot/commit/ca593a767ba8095bcbd97f330f8475a3a830a304)。本方案把下一次功能版暂称 v0.3.0。合并、打标签和发布均须单独执行。设计分支本身不改变现有下载。

以 [README](../../README.md)、[构建说明](../BUILD.md)、[发布说明](../release-notes.md)、[当前工作流](../../.github/workflows/release.yml)、[Rust 打包器](../../tools/package-release.rs)、[产物检查](../../tools/release-check/src/lib.rs)和[第三方说明](../../THIRD_PARTY_NOTICES.md)为回归依据。

## 1　上次公开交付的边界

| 系统与架构 | v0.2.0 原生构建机 | 交付格式 | 包数 | 下一版重点复验 |
| --- | --- | --- | ---: | --- |
| Windows x86_64 | windows-2022 | ZIP | 1 | 解压直接启动、无控制台、输入法、音频设备、Word 文件锁、中文路径 |
| macOS Apple Silicon | macos-14 | DMG、PKG、ZIP | 3 | 换可用原生 runner，检查架构、动态库和字体 |
| macOS Intel | macos-15-intel | DMG、PKG、ZIP | 3 | Intel 原生运行，签名、拖入应用程序和安装向导 |
| Linux x86_64 | ubuntu-24.04 | AppImage、RPM、tar.gz | 3 | 执行权限、桌面入口、音频设备、离线动态库 |
| Linux aarch64 | ubuntu-24.04-arm | AppImage、RPM、tar.gz | 3 | ARM 原生模型、音频后端、字体和打包工具 |

合计 **5 个系统架构组合、13 个程序包、1 份 SHA256SUMS.txt**。下列是 v0.2.0 实际上传的资产名，不含 GitHub 自动生成的源码压缩包。下一版只替换数字版本，文件名不带前缀 v。保留 macOS 的 arm64 和 Linux 的 aarch64 差异。

~~~text
BibiParrot-0.2.0-windows-x86_64.zip
BibiParrot-0.2.0-arm64-macOS.dmg
BibiParrot-0.2.0-arm64-macOS.pkg
BibiParrot-0.2.0-arm64-macOS.zip
BibiParrot-0.2.0-x86_64-macOS.dmg
BibiParrot-0.2.0-x86_64-macOS.pkg
BibiParrot-0.2.0-x86_64-macOS.zip
BibiParrot-0.2.0-linux-x86_64.AppImage
BibiParrot-0.2.0-linux-x86_64.rpm
BibiParrot-0.2.0-linux-x86_64.tar.gz
BibiParrot-0.2.0-linux-aarch64.AppImage
BibiParrot-0.2.0-linux-aarch64.rpm
BibiParrot-0.2.0-linux-aarch64.tar.gz
SHA256SUMS.txt
~~~

原工作流的 `macos-14` 已未列在当前[GitHub 托管运行器清单](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)中。预演时优先在原生 `macos-15` 上试建 arm64，并按[运行器镜像清单](https://github.com/actions/runner-images)复核 Intel 标签。每个 job 记录实际架构和 Rust host。更新构建机后再次核对最低可运行系统。现有 Info.plist 声明 11.0，不能单凭该数值承诺实机兼容。

- macOS 延续 ad-hoc 签名、未经过 Apple 公证的透明说明。检查应用包内二进制、依赖路径、签名与三种安装途径。将来如申请 Developer ID 与公证，单独处理凭据和发布说明。
- Linux 延续 Ubuntu 24.04 或兼容环境、glibc 2.39 起的基线。在干净系统中分别检查 AppImage 可执行、RPM 安装与卸载、tar.gz 解压启动及图标。构建机变更不得无说明抬高运行门槛。
- Windows 保留 ZIP 原生桌面应用、程序图标和无黑框启动。包内媒体工具和 DLL 可随应用移动，路径不依赖开发机。

## 2　每个包都要带什么

| 项目 | 现有约定 | 新增检查 |
| --- | --- | --- |
| 桌面程序 | Rust / egui，用户无需安装 Python | 编辑、点读和生成 DOCX 不要求安装 Office。系统打印可使用 Word 或其他兼容应用 |
| 媒体工具 | FFmpeg、ffprobe、ffplay 和必要的动态库。mpv 为可选配置 | 隔离 PATH、断网、禁用可选后端测试。新增音频库不可遗漏运行依赖 |
| 离线模型 | `thirdparty/models/whisper/ggml-base.bin` 和 `thirdparty/models/whisper-vad/ggml-silero-v6.2.0.bin` | 验证来源与摘要，解包后首启即可识别，保留原 VAD 配置 |
| 配置及文档 | `bibiparrot.toml`、README、THIRD_PARTY_NOTICES、许可证 | 路径按平台生成。追加升级、备份、Word 点读范围与冲突说明 |
| 视觉与语言 | 图标、logo、关于与支持入口、Font Awesome 图标、系统主题与本地化 | 检查新按钮、菜单、提示、错误、打印标题与读屏标签。应用图标在各平台正常显示 |
| 新的文档资源 | 上版无需 WordCraft | 六个 crate 所需字体、回退策略、实际分发的字体许可和归属。验证中文、英文、日文、韩文、西里尔文及重音字符 |
| 用户数据 | 分段、原始媒体和笔记留在本地 | 排除真实课程、示例私有录音、个人 DOCX、SQLite、日志、模型下载缓存、开发者路径和工作区截图 |

完整语言集为 `en`、`zh-CN`、`ja`、`la`、`ko`、`ru`、`fr`、`es`。`system` 跟随操作系统。界面语言与识别语言分别配置，英语课程切换中文界面后仍按英语对齐。支持旧格式和离线模式，练习助手按需打开。新功能不得依赖在线账号、上传或运行时下载。

## 3　从本地实验到可构建源码

| 依赖 | 建议锁定实验验证的来源 | 处理 |
| --- | --- | --- |
| WordCraft 0.22.0 | [698928a4](https://github.com/storytold/wordcraft/tree/698928a4827109dd1950440645dc412356da6c59) | 仅引入实际需要的模块，保留上游版权说明、NOTICE、ATTRIBUTION 及对应许可 |
| craft-libs | [c09cc994](https://github.com/storytold/craft-libs/tree/c09cc994ba803972cbf7ae7f0c911035a6f43ce4) | 按相同文档格式依赖锁定版本，记录本地适配差异 |
| egui / eframe / egui_extras / egui_kittest 0.37.0 | [dab3e05b](https://github.com/storytold/egui/tree/dab3e05b3ee4636814834c5d846e12ebcf133dc6) | 和 egui_dock 0.22.0 一起验证，避免同名类型来自两个编译实例 |
| winit 0.30.13 | [60d49bec](https://github.com/storytold/winit/tree/60d49bec0ab21a0f085dd0f89587771d42fdeda4) | 检查窗口事件、输入法、系统缩放与剪贴板 |
| SQLite、音频输出 | 拟选 rusqlite、rodio / CPAL，需先做平台验证 | 评估内置 SQLite 和 Linux ALSA 开发依赖，测试缺设备、休眠和设备切换 |

1. 以 Rust 1.95 或满足最终依赖的更高稳定版本做验证，记录实际编译器和链接器。保留 Clang/libclang、CMake、Windows MSVC 和原生媒体 SDK。保留 `GGML_NATIVE=OFF`，避免把构建机特定指令集带到用户机器。
2. 替换实验用的本地 PowerShell 临时目录复制流程。首选可直接解析的固定 Git revision 和根工作区补丁，若上游相对路径阻塞，则用仓库内可复现的最小 vendor 目录记录来源与补丁。禁止依赖父目录、个人视频或未提交的 `target`。新建干净 checkout 验证。
3. 提交 Cargo.lock，核查 `cargo tree -d` 与 `cargo tree -i egui`。UI 类型、窗口事件和粘贴板特性必须一致。检查包中未意外带入整个办公应用、在线校对或大体积语言包。
4. 保留 [现有许可证清单](../../THIRD_PARTY_NOTICES.md) 中 Windows BtbN LGPL 共享构建、Linux/macOS FFmpeg 构建差异、Whisper 与 Silero、Font Awesome 归属。按实际二进制再核对 WordCraft、craft-libs、OFL 字体和新增依赖。发布前收齐对应声明和分发材料。
5. 对工作流当前引用的 latest、main 下载项建立固定来源和校验清单。模型、FFmpeg SDK、打包工具和资源不得在预演与正式标签间悄然变化。报告每个平台包大小、启动时间和回归差异。

## 4　构建、预演和正式发布

现有 Actions 由 `v*` 标签推送或 `workflow_dispatch` 启动，五个平台构建并上传 `packages-*`。只有标签上下文且构建成功才执行 publish，下载合并到 dist，生成校验和后调用 `gh release create`。分支手动运行当前流程会跳过发布 job 内的汇总检查。

按原工作流和构建说明，在准备好对应平台依赖及模型后运行下列命令。平台参数使用矩阵的 `windows x86_64`、`macos arm64`、`macos x86_64`、`linux x86_64` 或 `linux aarch64`。

~~~sh
cargo test --locked
cargo test --locked --bin bibiparrot whisper_rs_segments_real_mp3 -- --ignored
cargo clippy --locked --all-targets -- -D warnings
cargo build --release --locked
cargo run --release --locked --bin package-release -- <platform> <arch>
~~~

汇总步骤在五组包下载到一个空目录后执行。

~~~sh
cargo run --release --locked --manifest-path tools/release-check/Cargo.toml -- dist
~~~

**建议拆成 build → verify → publish 三段。** 以下均为待实施改动。

- [ ] build 使用只读权限。原有测试外增加练习、媒体时钟、DOCX 往返、八语言键完整性和历史课程迁移回归。公开 CI 仅用可公开的夹具。
- [ ] verify 对分支预演和正式标签都运行。先核对五个 artifact 各自来源、架构和数量，再汇总，禁止同名覆盖。每项应来自同一提交。
- [ ] 当前 release-check 按后缀检验唯一且非空，并会给其他普通文件也生成摘要。增强为由 Cargo 版本生成 13 个完整名称，精确比较集合，拒绝零长度、重名、额外文件、旧版本和混入的目录。SHA256SUMS.txt 单独生成，只含 13 行。
- [ ] 负例覆盖「缺 ARM RPM」「重复 macOS ZIP」「夹入上个版本」「文件名大小写不同」「空包」「夹带课程」。正例解包验证主程序架构、动态库、配置和模型，并在干净机器断网启动。
- [ ] 从每种格式安装后跑通导入音视频、模型识别、句词点读、盲听、持久化、导出 DOCX、重开、回到原 Markdown。Windows 追加真实 Word 往返和中文输入法，其他平台追加兼容阅读器与打印预览。保留各平台结果和截图。
- [ ] 同步中英文 README、界面截图、BUILD、发布说明、许可、安装兼容性与已知限制。记录最低系统实测情况、未公证状态、离线能力及原声依赖。
- [ ] 先在功能分支手动预演，验证无写发布权限。版本确定后验证 `Cargo.toml`、锁文件、包名和标签完全一致。正式 publish 仅接受经批准的版本标签推送，依赖 verify 成功，只有该 job 获得 `contents: write`。
- [ ] 发布后从 Release 下载并逐个验 SHA-256，检查链接与平台说明。禁止用同名标签覆盖已公布内容。保留通过测试的上个版本下载入口。

## 5　退路与数据保护

- **新播放器异常**　关闭常驻音频开关，换回原播放器。不可精确播放时自动退到短语或整句。保留所有原始锚点。
- **Word 面板异常**　停用新面板，保留练习数据库、未同步队列和最后一个可打开的 DOCX。继续使用旧 Markdown 或导出副本。
- **迁移失败**　只回滚新表和新索引，原资料不动。恢复演习同时核对原文件摘要和新进度备份。外部 Word 冲突单独保留两个版本。
- **已发布缺陷**　暂停推荐受影响版本，说明受影响架构、数据备份和回退办法。用新补丁版本重新构建、校验和发布。v0.2.0 可继续打开原课程，新练习记录需由新版恢复。
- **GitHub 边界**　方案、可公开夹具和后续代码分批提交。公开仓库同步不包括个人学习库。当前设计文档提交不创建版本标签、不触发产品发布、不改默认分支。
