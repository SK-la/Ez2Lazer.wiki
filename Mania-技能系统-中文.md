# Mania 技能系统（中文）

[中文](./Mania-技能系统-中文) | [English](./Mania-Skills-System-English)

## 这是什么

本机 **osu!mania 技能画像**：用 Mina / Etterna 风格的 SSR、谱面结构标签（CSI）和段位证据分桶，在选歌、HUD 与 Local Profile 里展示。

算法分桶与 [mania-hub](https://mania-tracker.com) 的 player-skills **对齐**，但全部在本地计算与存储，不依赖联网排行。

> **易混**：这不是 xxy 星级（🌙）、也不是官方 Star Rating。HUD 雷达里的 **Xxy / PS** 模式属于谱面分析；**Skill** 模式才是本系统的玩家 SSR / 图案轴。

## 玩家在哪里看到

| 位置 | 内容 |
|------|------|
| 选歌 **Ez 分析楔形** | **DualPanel**（RC \| LN 段位 + skillset 格）+ 雷达可切 **Skill** |
| HUD **EzHUDRadarPanel** | 模式含 Metadata / Key Pattern / Xxy / **Skill** |
| HUD / 楔形 **EzHUDDanDualPanel** | 左右（或上下）RC 与 LN：侧标题段位 + jack/tech/speed/… 格 |
| 选歌面板 **ChartDan 标签** | 当前谱面的 nomod ChartDan（只读已算结果） |
| **Local Profile → Track → Skills** | 键位切换、Skills 雷达、DualPanel、SSR 条、Clear 列表 |

选歌侧重「这张图的 ChartDan + 你的 skillset」；Local Profile 侧重「重算后的完整玩家画像」。

## 核心概念

### SSR（玩家技能）

- 每局成绩 → Mina 向量 → 聚合写入玩家 SSR。
- **4K Skill 雷达**：Stream / Jumpstream / Handstream / Stamina / Jack / Chordjack / Tech 等轴（显示门槛约 `value ≥ 1`）。
- **6/7/8K Skill 雷达**：多用 **图案评分**（Overall SSR × 谱面 CSI patterns）；轴数量可随键位变化，属正常现象。

### CSI（Chart Skill Info）

- 谱面结构标签与簇（patterns、JackDemand、LeoBlack clusters 等）。
- 用来决定「哪张过关图」归档进 DualPanel 的 jack / tech / speed / … 格。
- **不是** xxy 星级。

### ChartDan

- 谱面段位估计：优先 **xxySR → Sunny 区间表**，否则用 MSD Overall；族信息仍可来自 MSD。
- 选歌热路径 **只读 Realm**，不在切歌时现场跑 Mina。

### DualPanel skillset 格

| 键位 × 侧 | 格 |
|-----------|-----|
| **4K RC** | jack / tech / speed / stamina |
| **6/7/8K RC** | jack / tech / speed / stream |
| **7K LN** | lngeneral / lntech / lninverse / lnrelease |
| **4K / 6K LN** | **无** skillset 格（仅侧汇总段位） |

归档规则（与 hub 对齐，摘要）：

- **4K jack**：本局 SSR 顶轴 ∈ {JackSpeed, Chordjack}，或 CSI `chordjack` / `speedjack`，或 `JackDemand`。
- **4K tech / speed / stamina**：Mina 轴 argmax（含 stamina / handstream 等特例）。
- **6/7K speed**：**仅** CSI 标签 `delay`（分数门槛 0.25）。
- **6/7K jack / tech / stream**：CSI 标签（有 clusters 时一并参与）。

### Clear quorum（格为何是空的）

某格 **primary** 归档 clear 数 **&lt; 4**（`CLEAR_QUORUM`）时 **不亮格**。这是合法空位，不是 UI 接线错误。

常见例子：4K jack、6/7K speed（delay 过关太少）经常因此为空。

侧标题段位另有 clear 窗口（`CLEAR_WINDOW = 20`）与 skillset 折叠规则。

## 4K 与 6/7/8K 差异

| | 4K | 6/7/8K |
|--|----|--------|
| Skill 雷达 | Mina SSR 轴 | 图案轴 `player_pattern.*`（轴数可变） |
| DualPanel speed | Mina Stream 相关桶 | **delay** 标签 |
| DualPanel jack | Mina jack 轴 / 标签 / JackDemand | CSI jack 等 |

## 数据落点

详见 [Ez Client Realm 架构](./EzClientRealm-架构-中文)。摘要：

| 数据 | 落点 |
|------|------|
| CSI / ChartDan / 玩家 SSR·pattern / dan skillset 缓存 | **`client.realm`**（Ez v8–v10） |
| 单局轴证据、dan clear 证据 | **`ez-local-profile.sqlite`** |
| 基线 xxy / Tag / 基线 PP | Realm `BeatmapInfo`（ChartDan 可读 xxy） |
| KPS / 列统计 | `ez-analysis_*.sqlite`（**不含** Skills） |

UI **只经 `EzSkillProvider` 读**。选歌 DualPanel **图侧只读**；玩家 skillset **写**发生在 Local Profile 重算。

## 如何重算

1. 打开 **设置 → 试验功能 / Local Profile** 相关入口，选择用户名后执行 Skills / Local Profile **重算**（`ComputeAsync`）。
2. 流水线：成绩聚合 → SSR / axis 证据 → dan clears → `RefreshDanSkillsets`。
3. CSI 版本升高后，需要 **再跑一次** 重算，DualPanel 才会吃到新标签。
4. ChartDan 可由后台分析 / MSD 任务回填；未算完时图侧可能暂时为空。

选歌界面本身 **没有** 重算按钮，只展示已有结果。

## 常见问题

**某格一直空？**  
先看该 skillset 的 primary clear 是否达到 4。证据不足时空格是预期行为。

**雷达 Skill 和 Xxy 模式不一样？**  
对。Xxy / Bracket / PS 看谱面难度结构；Skill 看玩家 SSR / 图案技能。

**和「本地账户」有什么关系？**  
无关。[本地账户](./本地账户-中文) 是离线登录；Local Profile Skills 是成绩技能重算与展示。

**和 BMS / 分支库 xxy 过滤？**  
无关。那些走 analysis / 分支 sqlite 的 xxy 路径，见 [选歌界面](./选歌界面-中文) 与 Realm 架构页。

## 相关页面

- [Ez Client Realm 架构](./EzClientRealm-架构-中文)
- [选歌界面](./选歌界面-中文)
- [HUD 组件](./HUD-组件-中文)
- [试验功能](./试验功能-中文)
- [FAQ](./FAQ)

## 维护者指针（简）

主要代码在 `osu.Game/EzOsuGame/Skills/`：`EzSkillProvider`、`EzSkillStore`、`EzPlayerSsrAggregator`、`EzPlayerDanAggregator`、`EzDanSkillsetFiling`、`EzChartDanEstimator`、`EzChartSkillInfo*`。  
UI：`EzHUDDanDualPanel`、`EzHUDRadarPanel`、`BeatmapEzAnalysisWedge`、`EzLocalProfileTrackSkillsBody`。  
诊断笔记（仓库内，非玩家文档）：`artifacts/skills-evidence-map.md`。
