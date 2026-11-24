# Mania 技能系统（中文）

[中文](./Mania-技能系统-中文) | [English](./Mania-Skills-System-English)

## 这是什么

本地的 **osu!mania 技能树**：根据你玩过的成绩，估出「你擅长什么键型、大概什么段位」，并在选歌、HUD、本地个人档案 里展示。

算法思路与 [mania-hub](https://mania-tracker.com) 的 player-skills **对齐**，但全部在本地计算与存储，全程不使用联网数据。近期版本将玩家技能摘要进一步 **落库到 Realm（Ez v12）**，并对 Mina 技能域采用 **A/B/C/D 命名** 便于对照代码与表。

> **易混**：HUD 雷达里的数据源中， **XxySR / PS** 看的是谱面难度结构，属Ez端特有；切到 **Skill** 才是本系统的技能指标（浮点）。
>
> **职责**：雷达只展示 **RC skill / LN skill**（浮点指标）；**DualPanel** 展示 Overall **Rating**、**RC dan / LN dan** 与 **danskill**（段位图/格）。二者不要混用。
>
> Skill / Beatmap 雷达：**全键** Mina 浮点。**Skill**=黄 MSD + 绿 SSR（只亮两边都有值的共性轴）；**Beatmap**=只亮谱面 MSD 有值轴（有多少显示多少）。Rating 不进雷达。hold 达 LN 门时可切 LN 结构浮点轴。

## 玩家在哪里看到

| 位置                                       | 你会看到什么                                                                                                                                   |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| 选歌左侧 **<font color=skyblue>Ez分析</font>** | 里面展示了 雷达图 和 段位面板。（这两个组件也可以在HUD中找到）<br/>在下拉栏中切换数据源到 **<font color=skyblue>Skill</font>**，并搭配 <font color=skyblue>Player</font> 名选择追踪的玩家档案 |
| HUD / **EzRadar (雷达图)**                  | 模式含 Metadata / Key Pattern / Xxy / **<font color=skyblue>Skill</font>**                                                                  |
| HUD / **DualPanel (双栏段位)**               | 一侧 **RC dan**、一侧 **LN dan**：侧标题是段位图，格子名是 **danskill**（格名常驻）。谱面 LN 有 ChartDan 半栏数据才显示（写入见下）                                      |
| 谱面卡左侧的 **谱面段位标签（ChartDan）**              | 当前谱面的 nomod 段位估计（只读已算好的结果） 、键型标签、Rating                                                                                                  |
| **Local Profile → Track → Skills**       | **键位芯片**切换 key（跟 UI，不跟选歌曲面）；技能雷达、双栏面板、SSR 条、过关（Clear）列表                                                                                                         |

选歌侧重「这张图大概什么段位 + 你对应方向的水平」；Local Profile 侧重「重算后的完整玩家画像」。

## 谱面分析轴

- Sunny SR4 持久化六个谱面技能轴，并在选歌技能轴面板展示。技能星随当前分析系统切换；列统计在摘要区，星级在评级区。
- **KeyPattern（EKP）** 是独立的谱面分析系统。五个轴按 Sunny 星级量化，并读取 Sunny 星级和 PP；Pattern 槽与玩家技能标签相互独立。
- 选歌技能轴的排序和分组跟随楔形右侧雷达图。分析库存轴也有雷达展示，批量计算由后台处理。
- ChartDan 的 LN 段位入账和展示都依据谱面物体计数。LN 比例按长条数除以谱面总物体数计算。

### 键位从哪来

| 场景 | key |
|------|-----|
| 选歌楔形 / HUD | 当前谱面 CS（无效时才用同图 ChartDan.KeyCount） |
| Local Profile → Skills | UI **键位芯片** |

该键没有玩家数据时显示空/0，**不会**拿别的键的数据顶上。Ez 的 **RC 与 LN 可同时展示**（不强制 hub 式互斥只亮一侧）。

**全部 skill / danskill 名词对照**（两张总表）：[Mania 技能与段位技能表](./Mania-技能与段位技能表-中文)。

### Skill 雷达：RC skill vs LN skill

| 条件（与 DualPanel LN 半栏写入一致） | 轴 |
|------|-----|
| **未**满足下方 LN 门 | **Skill**=MSD↔SSR 共性轴；**Beatmap**=仅谱面 MSD 有值轴 |
| hold 物件数大于 **LN 谱面最小 Hold 数**（`设置 -> Ez -> Ez 技能`，默认 **150**），**或** `holdRatio` ≥ hub LN-primary（非 7K **0.45** / 7K **0.375**） | **LN skill**：谱面 LN **结构**浮点（不是 MSD、不是段位） |

**LN skill 六轴（通用）**：Hold、Density、Overlap、Release、Chord、Hold P90（各轴归一化到 0–1 再画图；标签显示归一化浮点）。绿层暂无玩家 LN 结构聚合（为 0）。

**7K subtype 替换**（pattern 形状分 ≥ **0.2** 时替换对应轴的数值与轴名）：

| subtype | 替换 |
|---------|------|
| lngeneral | Hold |
| lninverse | Overlap |
| lnrelease | Release（仅 7K） |
| lntech | Chord |

命名上叫 **LN 结构 / LN feature**，不要叫「MSD LN」。

### 界面示意

![选歌：分析楔形 + DualPanel + ChartDan 标签](./images/Wedge-EzAnalysis.png)
![选歌：Panel 标签](./images/Panel-Skill.png)

*图 1 · 选歌楔形：双栏段位面板、谱面段位标签、雷达 Skill 模式入口*

![HUD：雷达 Skill 模式](./images/EzHUDRadarPanel-Skill.png)

*图 2 · 游玩 HUD：雷达切到 Skill，显示玩家各图案轴*

![Local Profile → Entry](./images/LocalProfile-Entry.png)
![Local Profile → Track → Skills](./images/LocalProfile-TrackScreen.png)

*图 3 · Local Profile：键位芯片、雷达、DualPanel、SSR 与 Clear 列表*

![设置：Local Profile 重算 / 数据维护](./images/SkillsCompute-SettingsEntry.png)

*图 4 · 设置入口：玩家技能重算，以及 realm MSD / DualPanel谱面 / 谱面技能链 等维护目标*

## 术语与缩写

正文后文会直接用这些词。先集中看一遍即可；细节不必一次记全。

| 术语 / 缩写                        | 白话                                                                                               |
|--------------------------------|--------------------------------------------------------------------------------------------------|
| **RC skill / LN skill**          | 雷达上的**浮点**技能指标（如 Mina 轴、图案评分）。不是段位。                                                                      |
| **RC dan / LN dan**              | DualPanel 侧栏的**段位**（段位图/标签）。                                                                                |
| **danskill**（段位技能）             | DualPanel 格子方向（jack、lngeneral…）；格**名常驻**，段位图按数据/条件显隐。                                                    |
| **SSR**（Skillset Rating）       | **玩家**在各图案方向上的水平分数。每局成绩先拆成向量，再聚合成你的画像。来自 Mina / Etterna 传统。                                      |
| **Overall / Rating**             | SSR / MSD 的「总难度」；DualPanel **仅 RC 列**顶行展示，LN 列不复用同一 Overall。                                           |
| **MSD**（Mina Skill Difficulty） | **谱面**侧的 Mina 难度向量（各图案轴 + Overall 等）。后台算好后写入 Realm，供 ChartDan、部分 6/7/8K 图案评分使用。                  |
| **CSI**（Chart Skill Info）      | **谱面结构信息**：这张图偏 jack / delay / tech 等标签与簇。用来决定「某次过关该归档进 DualPanel 的哪一格」。**不是** xxy 星级。           |
| **ChartDan**                   | **谱面段位估计**（这张图大概几段）。优先用基线 **xxySR → Sunny 区间表**；没有可用 xxy 时退到 MSD Overall。选歌：**先读 Realm**，再对当前选中谱面 **异步 live 重算**（含 nomod / 转 key，对齐 xxySR），结果覆盖显示、不写回。 |
| **DualPanel**                  | 选歌/HUD 上的 **双栏段位面板**：RC / LN 可同时有内容。侧标题是 **dan**，格子是 **danskill**。谱面侧同 ChartDan（Realm → live）；无二次门限。 |
| **skillset / 格**               | 同 **danskill**。                                                                                          |
| **分桶 / 归档（filing）**            | 把一次过关归进某一个 skillset 格的规则。与 mania-hub 对齐；玩家文档不必抠实现细节。                                             |
| **Clear**                      | 计入证据的过关成绩（用于段位侧标题与各格）。                                                                           |
| **Clear quorum（满员门槛）**         | 某格要 **亮出段位图**，该方向的主归档过关数至少要达到 **4**。不到 4 则格名仍在、段位图空——这是预期。                                       |
| **RC / LN**                    | Regular Clear 与 Long Note。Ez **可同时展示**两侧（与 hub「主身份互斥」不同）。                                              |
| **Mina / Etterna**             | 本系统 SSR、MSD 所沿用的难度与技能传统（开源 MinaCalc 等）。                                                          |
| **xxy / xxySR / 🌙**           | 另一套谱面星级分析，雷达里的 Xxy 模式。ChartDan **可以读**基线 xxy，但 Skill 雷达本身不是 xxy。                                 |
| **Local Profile**              | 本机玩家档案页；**Track → Skills** 看完整技能画像。玩家侧 SSR / DualPanel **写入**发生在这里的重算，不是选歌按钮。                    |
| **BDSP**（后台数据任务）               | 启动后后台补算缺失的 MSD、CSI、ChartDan 等。玩家一般只需知道「缺数据时后台会慢慢填」，不必记缩写。                                        |

### DualPanel 各键位有哪些格

完整格释义见 [技能与段位技能表 · 表二](./Mania-技能与段位技能表-中文#表二--danskill段位技能--dualpanel-格)。

| 键位 × 侧         | 格子                                         |
|----------------|--------------------------------------------|
| **4K RC**      | jack / tech / speed / stamina              |
| **6/7/8K RC**  | jack / tech / speed / stream               |
| **7K LN**      | lngeneral / lntech / lninverse / lnrelease |
| **4K / 6K LN** | 布局仍显示 lngeneral / lntech / lninverse / lnrelease **格名**（第一列常驻）；段位图/归档仍主要在 7K 有证据时亮 |

### 4K 与 6/7/8K 的直觉差异

|                     | 4K                  | 6/7/8K                                      |
|---------------------|---------------------|---------------------------------------------|
| Skill 雷达 | Mina SSR ↔ MSD | 共性轴对比；Rating 不进雷达 |
| Beatmap 雷达 | 仅谱面 MSD | 有多少真实轴显示多少；无玩家层 |
| Skill 雷达（LN skill） | 同上：与 DualPanel LN 门控一致时切六结构轴 | 同上；**7K** 可用 subtype 替换 Hold/Overlap/Release/Chord |
| DualPanel 的 speed 格 | 偏 Stream 一类 Mina 结果 | 主要靠 CSI 的 **delay** 标签过关                    |
| DualPanel 的 jack 格  | Mina jack 相关轴 / 标签  | CSI 的 jack 类标签等                             |

某格一直空：先看该方向过关是否够 4 次。例如 4K jack、6/7K speed（delay 过关少）经常因此为空。

## 数据落在哪、对应哪次重算

详细文件模型见 [Ez Client Realm 架构](./EzClientRealm-架构-中文)。这里只回答：**我在设置里点哪个，才会动到技能系统的哪一块。**

### 两套入口（不要混）

| 入口                            | 路径（大致）                                         | 管什么                                                        |
|-------------------------------|------------------------------------------------|------------------------------------------------------------|
| **Local Profile / Skills 重算** | 设置 → 试验功能（或 Local Profile 相关）→ 选用户名后重算         | **玩家侧**：成绩聚合 → SSR → 过关证据 → DualPanel 各格。选歌界面 **没有** 这个按钮。 |
| **数据维护**                      | 设置 → Ez → **数据维护**（选目标 → 执行；可选「补算缺失」或「强制全部重算」） | **谱面侧缓存**与其它分析库：MSD、CSI、ChartDan、xxy、Tag、KPS 等。            |

启动时后台也会 **自动补算缺失** 的 Realm 项（MSD / CSI / ChartDan 等）；数据维护里的「强制全部重算」会先清再算，适合版本升级或结果明显不对时。

### 雷达色层（黄=谱面 / 绿=玩家）

| 层 | 数据 | 入口 |
|----|------|------|
| **4K 黄** | 谱面 MSD | 数据维护 → **Realm MSD** |
| **4K 绿** | 玩家 SSR | **Local Profile → Skills 重算** |
| **6/7/8K 绿** | 玩家 SSR（无则该轴不进 Skill 共性） | **Local Profile → Skills 重算** |
| **6/7/8K 黄 / Beatmap 模式** | 谱面 MSD | **Realm MSD** / 选歌 live |
| **Local Profile 雷达** | 仅玩家（应亮**绿**层；无当前谱面则黄空） | 同上 Local Profile 重算 |

### 技能相关：数据 ↔ 维护目标

| 你看到的 / 关心的               | 主要存在哪                                                              | 对应维护或重算                                                    |
|--------------------------|--------------------------------------------------------------------|------------------------------------------------------------|
| 谱面 MSD（4K 雷达黄、DualPanel **Rating**、Dan 供料） | `client.realm`                                                     | 数据维护 → **Realm MSD**；启动后台也会补缺失                             |
| DualPanel 谱面侧（CSI 分格 + ChartDan 段位/stamp；**不含 Rating**） | `client.realm`                                                     | 数据维护 → **Realm DualPanel谱面 (CSI+Dan)**（假定 MSD 已齐）             |
| 冷库一键（MSD+CSI+Dan，含 Rating） | `client.realm`                                                     | 数据维护 → **Realm 谱面技能链 (MSD+CSI+Dan)**                          |
| 玩家 SSR、图案评分、DualPanel **玩家**格 | 摘要在 `client.realm`；单局轴证据 / Clear 证据在 **`ez-local-profile.sqlite`** | **仅** Local Profile / Skills **重算**（不是上述 Realm 下拉项）      |
| 基线 xxy（🌙，ChartDan 优先读）  | `client.realm` 的谱面字段                                               | 数据维护 → **Realm Xxy 星级**                                    |
| 视频/故事板 Tag 等             | `client.realm`                                                     | 数据维护 → **Realm Tag**（与 Skills 无直接关系）                       |
| 基线 PP                    | `client.realm`                                                     | 数据维护 → **Realm PP**（与 Skills 无直接关系）                        |
| KPS / 列统计（选歌折线等）         | `ez-analysis_*.sqlite`                                             | 数据维护 → **SQLite 主库 kps/KPC**（**不属于** Skills）               |
| 分支曲库预计算 xxy/PP           | 分支 sqlite                                                          | 数据维护 → **SQLite 分支曲库 xxy/PP**（**不属于** Skills）              |

> Rating 不对请跑 **MSD** 或 **谱面技能链**，不要指望 DualPanel 场景修 Rating。  
> CSI 算法版本升高后：谱面 CSI 会由后台 / DualPanel 场景更新；玩家 DualPanel 要吃到新标签，还需再跑一次 **Local Profile 重算**。
### 读与写（玩家向）

- 选歌 DualPanel、雷达 Skill：**先读 Realm**，再对当前选中谱面异步 live（对齐 xxySR）。DualPanel 谱面段位：nomod 且 Realm 已完整时保留 Sunny 段位图；有 mods 或缺半栏时用 live 覆盖（nomod live 仍带 xxy）。不写盘。
- 图侧（MSD / DualPanel CSI+Dan / 技能链）空着：等多启动几次后台补完，或到数据维护里对对应目标执行补算/强制重算。
- 玩家侧格子/雷达绿层空着或过时：到试验设置跑 **Local Profile 重算**；光重算 MSD **不会**刷新你的 SSR 画像。
- DualPanel **Rating** 不对：跑 **Realm MSD** 或 **谱面技能链**，不要只跑 DualPanel 场景。

## 常见问题

**某格一直空？**  
先看该 skillset 的主归档过关是否达到 4。证据不够时空格是预期行为。

**雷达 Skill 和 Xxy 模式不一样？**  
对。Xxy / Bracket / PS 看谱面难度结构；Skill 看 **RC skill**（SSR/图案）或 **LN skill**（谱面 LN 结构浮点）。LN 切换条件与 DualPanel ChartDan LN 半栏相同（hold&gt;100 或 hub 占比）。都是浮点，不是段位。

**DualPanel LN 侧没有段位图？**
谱面 **LN dan** 来自 ChartDan 半栏：写入条件为 hold 物件数大于 **LN 谱面最小 Hold 数**（`设置 -> Ez -> Ez 技能`，默认 **150**，范围 0–1000；用与选歌 `ln>` 相同的 Realm 字段 `BeatmapInfo.EndTimeObjectCount`），**或** holdRatio 达到 hub 比例（非 7K **0.45** / 7K **0.375**）。不另存 MSD `hold_count`。改这个滑条不会追溯已落盘的 ChartDan，需要 **数据维护 → Realm 谱面技能链** 重算。RC 半栏可同时写入（Ez 不互斥）。DualPanel **不再二次门限**——没有存下来的 `LnLabel` 就不显示。旧库需跑 **数据维护 → Realm ChartDan**（或 DualPanel CSI+Dan）补算。玩家侧 LN dan 仍要 Local Profile Skills 重算。LN 列 Rating 显示 `LnRawDan`（有则），不复用 RC Overall。

**和「本地账户」有什么关系？**  
无关。[本地账户](./本地账户-中文) 是离线登录；Local Profile Skills 是成绩技能重算与展示。

**和 BMS / 分支库 xxy 过滤？**  
无关。那些走 analysis / 分支 sqlite 的 xxy 路径，见 [选歌界面](./选歌界面-中文) 与 Realm 架构页。

**改过空谱再保存，MSD / 段位会更新吗？**  
会按 **谱面内容哈希** 识别。内容变了等于新哈希，会当缺数据重新补算；内容没变则不会反复弹窗重试不可评级结果。

## 相关页面

- [Mania 技能与段位技能表](./Mania-技能与段位技能表-中文)（全部 skill / danskill 对照表）
- [Ez Client Realm 架构](./EzClientRealm-架构-中文)
- [选歌界面](./选歌界面-中文)
- [HUD 组件](./HUD-组件-中文)
- [试验功能](./试验功能-中文)
- [FAQ](./FAQ)

## 维护者指针（简）

主要代码在 `osu.Game/EzOsuGame/Skills/`：`EzSkillProvider`、`EzSkillStore`、`EzPlayerSsrAggregator`、`EzPlayerDanAggregator`、`EzDanSkillsetFiling`、`EzChartDanEstimator`、`EzChartSkillInfo*`。  
UI：`EzHUDDanDualPanel`、`EzHUDRadarPanel`、`BeatmapEzAnalysisWedge`、`EzLocalProfileTrackSkillsBody`。  
数据维护枚举：`EzDataRebuildTarget`（RealmMsd / DualPanel CSI+Dan / 谱面技能链 MSD+CSI+Dan 等）。  
诊断笔记（仓库内，非玩家文档）：`artifacts/skills-evidence-map.md`。
