# 在现有 Rust 工程中接入专注听写

[返回产品与布局](README.md) · [验收用例](acceptance.md) · [发布清单](release.md)

本文把公开发布、工作目录实验和下一步开发分开记录。文中的新模块、表、事件和阈值为设计建议。

## 1　先划清现有能力

| 层次 | 可核对的实现 | 接入决定 |
| --- | --- | --- |
| [v0.2.0 主程序](https://github.com/bibiparrot/bibiparrot/tree/ca593a767ba8095bcbd97f330f8475a3a830a304) | eframe 0.32.3、egui_dock 0.17、Markdown 文档、媒体库、分段树、播放器和助手 | 保留课程读取、原五面板与旧编辑器。专注模式做成另一套布局 |
| [分析](../../src/analysis.rs)与[设置](../../bibiparrot.toml) | FFmpeg 解码 16 kHz 单声道 PCM，按 10 ms RMS 窗和停顿初分，Whisper 并行识别、按次序返回词、最后按标点整理。保留 VAD 路径 | 复用识别，补分析版本、边界健康检查和手工调整层 |
| [链接](../../src/markdown.rs)与[界面](../../src/app.rs) | `LinkTarget` 支持句和词。`ui_dictation`、`resolve_target`、`play_target` 已连通笔记和播放 | 保留旧 URI 解析入口，增加范围解析和独立练习控制器，所有面板发同一组播放命令 |
| [音频](../../src/media.rs)和[画面](../../src/video.rs) | `ProcessPlayer::position_ms` 在 FFplay 路径用更新的游标，其他播放路径按起播时刻和倍速估算 | 整片兼容旧后端。频繁的短片段点读优先常驻音频流，统一媒体时间 |
| [项目](../../src/model.rs)和[工作区](../../src/workspace.rs) | `library-v2.json`、项目版本 6、`workspace.json`、`segments.json` 和 `dictation.md`。`save_lesson` 不改分析文件 | 新数据按课程旁存，老版本读写边界不变 |
| 本地 egui 升级实验 | egui / eframe 0.37.0、egui_dock 0.22.0，统一 WordCraft 使用的 Git 来源 | 升级单独合并。先验证旧交互和打包，再接入 Word 面板 |
| 本地 WordCraft 实验 | Windows 上三句、17 词、手工边界，验证原声双向高亮、按控件编辑、保存重开、Word 往返。样例单页 A4，26 个内容控件 | 支持固定题型的路线可行。仍须验证多页、长课、自动切分、真实视频时钟和另外四个平台组合 |

工作目录的实验源码和个人录音没有纳入本设计分支。可公开复验的材料是[单句样例](prototype.html)。浏览器样例不依赖 Rust 或 WordCraft。

### 设计取舍

| 选择 | 工程成本及限制 | 用途 |
| --- | --- | --- |
| 沿用 Markdown | 已有链接、易做文本差异。打印布局、字段保护、Word 往返需另建转换和映射 | 旧课程、自由笔记、迁移兜底 |
| 直接编辑受控 DOCX | 要解决分页、字体、控件、输入与文件冲突。能保持打印结构并将同一目标关联到两个不同词形 | 新版主路径 |
| 整套 WordCraft 应用嵌入 | 会同时引入会话、命令、剪贴板、标尺、绘图、表格、导入、校对和打印等依赖 | 仅在需要任意文档编辑时重新评估 |

[WordCraft 0.22.0 的 canvas](https://github.com/storytold/wordcraft/blob/698928a4827109dd1950440645dc412356da6c59/crates/ui-egui/src/canvas.rs) 的 `show` 接收完整的 `WordApp`。直接拷贝 canvas 会留下大量应用依赖。建议封装 `doc / docx / fonts / geom / layout / render` 六个 crate。由 BibiParrot 持有课程、命令路由、egui 窗口和输入焦点。见[文档模型](https://github.com/storytold/wordcraft/tree/698928a4827109dd1950440645dc412356da6c59/crates/doc/src)、[排版命中](https://github.com/storytold/wordcraft/blob/698928a4827109dd1950440645dc412356da6c59/crates/layout/src/hit.rs)及[底层 DOCX 库](https://github.com/storytold/craft-libs/tree/c09cc994ba803972cbf7ae7f0c911035a6f43ce4)。

## 2　把业务规则放在面板外

~~~text
现有分段树 / 新的练习纸面 / Word 页面 / 旧 Markdown / 三行时间条
         │ Intent                              ↑ ViewState
         ▼                                     │
    PracticeController ──→ Alignment + Scheduler ─┘
         │                 │                 │
     PlayRequest        AttemptEvent      DocumentEdit
         ▼                 ▼                 ▼
    PlaybackService    StudyStore         BookAdapter
         │                 │                 │
    PositionEvent      SQLite 事务        WordCraft → DOCX
         └──→ 当前时间 → 目标 ID → 所有可见控件矩形
~~~

| 新建或调整 | 单一职责 | 最小接口 |
| --- | --- | --- |
| `src/practice/mod.rs` | 处理用户意图、状态转换、防重复提交 | `dispatch(intent) -> effects`，`view()` 按盲听权限裁剪 |
| `src/practice/anchor.rs` | 校验词区间、合并范围、重切后匹配 | `resolve(anchor, revision, context)` |
| `src/practice/diff.rs` | 对齐原文和听写，保留原始文字与映射 | `compare(reference, heard) -> Vec<Difference>` |
| `src/practice/schedule.rs` | 筛选、降级、次日复测、撤销 | `next(now, budget)`，注入时钟，单测不依赖系统日期 |
| `src/practice/store.rs` | 本机事务、历史、迁移、恢复 | `commit(command_id, events)`，`resume(lesson_id)` |
| `src/playback.rs` | 分配播放代次、调速、循环、时钟、视频帧 | `play(request)`、`cancel(generation)`、`position()` |
| `src/book/{document,paper,export}.rs` | 字段绑定、Word 往返、页面纹理与打印 | `apply_edit`、`hit_test`、`export_snapshot` |
| `src/app.rs` 和新建 `src/practice_ui.rs` | 将 dock、菜单、输入法事件转为意图，绘制裁剪后的状态 | 旧应用仍为顶层。练习面板不直接启动子进程或写文件 |

识别、解码和排版在有界后台任务中进行。UI 线程只消费快照和轻量事件。切课程时取消上个课程的任务。消息至少携带 `lesson_id + revision + generation`，不匹配即丢弃。数据库单写者串行提交，每个命令有幂等键。重复点击「下一题」不能新增两条尝试。

## 3　长材料怎样变成能点的最小片段

1. **初分。** 沿用相对阈值 16 dB、650 ms 静音、200 ms 语音外扩、15 秒上限，2 个识别 worker，自动线程预算最多 8。保留原配置可覆盖。超长材料后续分块解码，块间保留上下文，由区间中点决定归属，交界处去重，统一换回源媒体毫秒。每小时 16 kHz 单声道 f32 约 220 MiB，避免同时保留整课 PCM、每句副本和波形纹理。
2. **可用性。** `AnalysisProgress::Sentences` 仅表示初分就绪，允许试听。`SentenceWords` 对应区间通过校验后可听写。最终标点合并可能改变句号。冻结当前题本次所见的词串和区间，后台生成下一版映射，再切题。
3. **语义缩短。** 过长句在已识别标点或长停顿处优先分为约 3–8 秒的小段。允许合并过短应答，始终保留回听完整原句的入口。没有可靠词时间的语言先提供句级和手选 A/B。
4. **检查。** 使用整数毫秒、左闭右开区间 `[start,end)`。验证有序、非空、同一媒体、在句界内。检查严重重叠、完全包含、时间倒退、极短词和缺失时间。先把低于 80 ms 或重叠超过较短词一半的区间标为可疑，样本校准后调整。不得靠排序、平均分字或截断相邻词伪造精度。
5. **降级。** 本地案例中 the 为 176300–176800，only 为 176330–176660，另有约 10 ms 的 am。先把冲突词组作为一个可播放短语，同时保留原文的独立词。仍不可靠就播整句。显示「连在一起读，先听这一小段」。手工校准后可以缩回单词。
6. **修边。** 默认点读优先采用可信边界。原 `word_boundary_padding_ms` 是分析阶段词尾保护，`word_padding_ms` 是播放上下文，原设置均为 80 ms。避免叠加两次。对短词按邻近静音裁剪，找不到静音可选「多听一点」。拖动 A/B 产生独立覆盖记录，允许还原。
7. **连听抓取。** 在当前句中按 M 收入该句，在下一句开始后 800 ms 内优先取上一句并给「改为当前句」入口。停顿中取刚结束的句子。边界还未生成时暂存绝对时间点，分析完成后再确认。重复标记同一范围增加疑问次数，队列只出现一次。

## 4　让误听、词形和原声对应

保留原始字符串，单独产生用于比较的词元。规范化空白、大小写、弯引号和句末标点，保留缩写、否定和词尾信息。建立词元到原始字形范围的索引，避免用 UTF-8 字节下标直接切 Unicode 字符。英文按词做最小编辑距离对齐，等价解优先连续匹配和相邻上下文。每句单独计算，长输入限长并允许拆分。识别原文未确认时，差异只作为核对建议。

| 情形 | 例子 | 产生的播放目标 |
| --- | --- | --- |
| 替换 | December → November | 两个字段绑定同一个原词 |
| 漏听 | Today 26th. | is 与 November 各有占位，支持合并为一个短语或分别练 |
| 多写 | Today it is … | it 关联前后词的间隙，播相邻短语并标「多写」，不虚构 it 的时间 |
| 一对多或多对一 | can't ↔ can not | 词典明确等价时接受，保留原写法。否则提示整段人工核对 |
| 重复词 | … only … only … | 使用上下文选取具体出现位置。多个同等候选提示点击确认 |
| 拼写、同音和数字 | their / there，26th / twenty-sixth | 可以单列拼写问题。数字等价由课程规则决定。听觉和拼写判定分别记录 |
| 原文有误、抢答或空白 | 识别漏词、整句未写 | 前者转待核对并暂停计分。空白先练整句，允许手选最难位置 |

相邻错误先推荐一个可听清的短语，保留各子目标。合并后的父范围只负责编排播放，不能重复计分。手选跨句范围拆成同一组中的多条目标。多次出现相同拼写可汇总展示，掌握记录按原声出现位置独立计算。

## 5　剔除与再进入

把「当前屏幕」「本轮队列」「长期掌握」分开。离开屏幕可以只是跳过，移出本轮可以只是刚订正成功。长期掌握需要独立复测。以下间隔与次数均为可修改的初值。

| 事件 | 当下处理 | 后续处理 |
| --- | --- | --- |
| 初次独立写对且有信心 | 退出本轮 | 记首次通过，次日检查原句。连听未标记的内容仅记听过 |
| 写错、漏写或主动标不熟 | 加入难点并保留原始答案 | 优先练最小可靠范围，允许改为整句 |
| 看过答案后写对、慢放后写对 | 移出本轮，标「已订正」 | 至少隔两道其他题再听自然语速的原句，题数不足可延至下次 |
| 原速、首次播放、无提示、整句中目标正确 | 同句多个到期目标合并播放，分别判定 | 同一天最多记一次独立通过。隔日再次通过才标「已掌握」 |
| 已掌握 | 退出日常难点队列 | 建议 3、7、14 天抽查。连续通过后转低频抽查。允许关闭 |
| 复测又错 | 清零该目标的连续通过次数，恢复待练 | 保留历史。其他正确位置保持原状态 |
| 跳过、请帮忙、原文有疑问 | 不计通过，不强迫循环 | 跳过留在未完成，另两类进入家长待核对列表 |
| 撤销移出 | 恢复最近一次队列变化 | 追加撤销事件，不删除原作答 |

选题优先级为未完成的订正、已到期复测、新句。每类先按到期时间、最近失败次数、原声顺序排序。连续失败的题至少穿插一道其他题，队列只有一题时提供暂停。未标记的连听内容默认抽查 10%，不足一组时至少一题，抽查失败只把相关位置加入重点。预算耗尽时保留队列快照。用本地日历日期判断跨天，保存 UTC 时间和当时的本地日期，系统时钟回拨不增加通过次数。

## 6　同一条时间线驱动声音、画面和文字

~~~rust
struct PlaybackRequest {
    lesson_id: LessonId,
    revision: RevisionId,
    target: TargetId,
    core: Range<u64>,      // 源媒体中的准确区间，单位为毫秒
    audible: Range<u64>,   // 含可选上下文，不能反写 core
    rate: f32,
    repeats: u8,
    gap_ms: u32,
    generation: u64,
}
~~~

- **文字到音频。** 屏幕坐标先逆变换到页面坐标，命中可见控件的矩形列表，读取目标 ID，经版本和媒体校验后生成请求。旧链接走同一个解析器。未找到媒体、映射有歧义时提示修复，禁止默认播放第一句。
- **音频到文字。** 后端回报源媒体时间。按句索引二分到词区间，再查目标到原文、误听、词条、时间条的反向索引。区间起点亮起，终点归下一词，停顿清空。短语中原文逐词跟随，误听短语保持整体描边。只重绘可见区域。动态高亮独立绘制，不改变 DOCX 样式、撤销栈或文件修改时间。
- **常驻音频。** 试用 rodio / CPAL 输出，FFmpeg 按需解码到缓存，保留当前句及前后句，缓存初始上限 64 MiB。按采样帧裁剪，不为每次点词创建外部进程。使用实际已消费的采样帧及速率分段换算媒体时间，记录输出延迟。变速需验证音高，必要时用 FFmpeg atempo。外部后端保留为长片和设备故障回退。
- **视频。** 每次 seek 从前一个可解码关键帧开始，丢弃目标前帧，按音频媒体时间选画面。迟到时丢帧，禁止启动第二条音轨。盲听可仅显示波形。无音轨时提示选择其他材料。
- **打断。** 新请求先使旧 generation 失效，再停止上个音源、未开始的循环定时器及待显示帧。循环间隔按真实时间计，初值 600 ms，间隔内清除高亮。拖动、暂停、变速、切题后旧回调不能恢复上一段声音。设备不可用时保留当前位置与草稿并显示重试。

## 7　存储协议与防止错绑

### 文件归属

~~~text
<课程>_bp/
  workspace.json                    原课程资料
  audio/                            原有音频资源
  segmentations/segments.json        仅分析流程写入
  dictations/dictation.md             原 Markdown 保留
  study/study.sqlite3                 新建，练习、锚点、修订、进度
  study/backup/                       迁移前与数据库升版前的备份
  dictations/workbook.docx            可编辑的课程错题本
  dictations/exports/                 按日期导出的练习页和答案页
~~~

路径沿用工作区配置。对同名不同扩展名、清理字符后重名的媒体，在创建前核验媒体身份，有冲突才追加短 ID。旧目录不自动改名。只读介质可在应用数据目录创建学习副本，记录原媒体指纹并允许重定位。新旧程序同时打开同一课程需提示写入占用。

### 一个目标的快照示例

~~~json
{
  "schema": 1,
  "lesson_id": "lesson-demo",
  "media_id": "media-demo",
  "revision": 3,
  "target_id": "t-0238",
  "source": {"sentence": "s060", "words": [3, 4], "start_ms": 176470, "end_ms": 176862},
  "reference": "only",
  "reference_source": "human_confirmed",
  "heard_first": "old",
  "kind": "substitution",
  "range_source": "manual",
  "phase": "needs_practice",
  "independent_days": 0
}
~~~

示例 ID 为缩写，正式生成不透明唯一 ID。词范围为从零开始的半开区间。`s060` 和下标只用于追溯某次识别结果。新分段不得按序号覆盖旧映射。音视频内容指纹、时长和音轨共同确认媒体身份，路径可变。大文件先按大小和局部摘要找候选，在需要重绑时以完整内容摘要确认。

### 建议的最小 SQLite 模型

| 表 | 核心列 | 约束 |
| --- | --- | --- |
| `lesson` / `revision` | lesson_id、media_id、fingerprint、duration_ms、audio_track、revision_id、segments_digest、config_digest | 每次稳定分析生成新版本，记录实际使用的媒体和识别设置 |
| `target` | target_id、lesson_id、parent_id、kind、created_at | 同一单词的两次出现使用不同 ID。子范围可成组 |
| `anchor` | target_id、revision_id、serial、sentence_ref、word_range、start_ms、end_ms、reference、context、quality、source | 每次修边新增版本，保留原始区间。校验起止、媒体时长和唯一活动映射 |
| `attempt` / `attempt_target` | attempt_id、command_id、session_id、raw_input、reference_snapshot、played_count、rate、help_flags、created_at、target_id、answer_range、outcome | 一次整句作答关联多个目标。首次输入只追加。幂等键唯一 |
| `event` / `progress` | event_id、target_id、kind、before、after、local_day、streak、due_at、last_event_id | 撤销用补偿事件。按状态和到期日期建索引，进度可重放 |
| `session` / `draft` | session_id、mode、revision、cursor、ordered_targets、budget、selection、text、updated_at | 提交事务成功后才清草稿和转题。重启不自动播放 |
| `field` / `book_revision` | field_id、target_id、role、value、edit_rev、control_tag、base_digest、export_seq | tag 唯一且可跨页定位，记录上次同步快照，支持三方比较 |

每次提交在同一事务写入答案、各目标判定、调度、下一题游标及待导出序号。输入空闲约 500 ms 存草稿，失焦和退出时强制落盘。遇磁盘满时保留内存和编辑内容，显示「尚未保存」，允许另存副本。禁止在未提交时清空编辑框。

### 重切与旧课迁移

1. 打开旧课只读预检，确认目录和媒体身份，记录原文件摘要。进入新版前使用同目录临时文件与备份。老课程默认仍用原 Markdown，可显式「复制到新听写本」。
2. 解析 `bibi://sentence/s001` 与 `bibi://word/s001/w002`，在原分段快照中解出准确时间与上下文。导入为已有书签或笔记，不猜测孩子是否写错。无法转换的排版保留原文与入口，逐项报告未解析链接。
3. 对同一来源摘要重复执行导入不产生重复目标。比对原链接数、已导入数与待处理数。失败回滚新增事务，旧 JSON、Markdown 和原分段内容不变。新模式自动保存不得调用会重写旧笔记的整套 `save_lesson`。
4. 重新识别时先锁定相同媒体，在原时间附近搜索参考词序列并核对上下文。首版建议时间交并比至少 0.6、规范化文本一致且候选唯一才自动迁移。多个候选、音轨变化和手工边界冲突送待确认，旧原声仍可按原时间听。人工修订原文保留当时识别和判定，重新评估受影响的记录。
5. 退出新版可切回旧模式。另存的 DOCX、新练习数据库和原 Markdown 分开保留。导出整课备份使用 SQLite 备份接口或关闭连接后的完整一致快照，避免只复制正在写入的数据库主文件。

## 8　受控 Word 编辑与交换

**内容模型。** 每道题建立题号、日期、时间码、首次听写、准确原文、最新订正、错因和下次日期。控件标签采用 `bp1_<field_id>`，数据库保存字段到目标及角色的映射。原文与误听关联同一目标但拥有不同控件。整句时间码也有独立控件。尽量使用短 ASCII 标签，不写路径、儿童姓名或完整答案。录入时使用 egui 行内输入框和系统输入法，确认后通过 WordCraft 段落原语更新控件范围，批量粘贴跨段先预览。

**文档与事务。** 音频时间、历史和调度由数据库负责，WordCraft 内存文档直接承载可编辑字段和格式。每次编辑先生成可撤销命令，落库记录字段修订和待保存序号。空闲约一秒或 Ctrl / Cmd + S 后序列化 DOCX 到同卷临时文件，重新读回并核对控件、段落与正文，确认外部文件摘要未变化再原子替换，最后更新已导出序号。数据库提交与文件替换之间崩溃时，按序号和摘要判定已写、待重做或冲突。界面分别报告「练习已保存」「Word 待同步」。

**外部 Word 编辑。** 对上次共享快照、本机字段、外部字段做逐项比较。只有外部改动且控件完整时，允许导入可编辑字段并生成事件。双方修改同一字段时并排显示两份。遇锁定、丢失标签、重复标签或未知文档结构时保持外部文件原样，允许另存副本。复制文件重名不得重写课程。外部改动受保护的原文只能进入人工核对。禁止自动执行嵌入内容和访问外部资源。

**页与命中。** 只缓存视口和相邻页。缓存键包含页面版本、字体和缩放。重新排版、换行、滚动后用 `selection_rects` 重建一个字段对应的全部矩形，避开零宽控件标记。优先命中最小具体词，再到父短语。单字母 I、跨行短语和重复 only 均有独立回归用例。编辑时冻结该页自动滚动，提交后回到同一字段。

**打印。** 从选定课程和日期冻结快照，按同一组题号生成三种独立文档。生成练习页时只写空行和必要题号。验收时解包检查正文、批注、修订和属性都不含答案。先支持 DOCX 导出和系统应用打印。应用内打印或 PDF 可在跨平台版面通过后另行接入。
