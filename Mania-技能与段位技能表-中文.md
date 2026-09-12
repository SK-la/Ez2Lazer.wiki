# Mania 技能与段位技能表（中文）

[中文](./Mania-技能与段位技能表-中文) · 上级：[Mania 技能系统](./Mania-技能系统-中文)

本页用**两张表**集中解释：雷达上的 **skill（浮点）**，以及 DualPanel 上的 **danskill（段位技能）**。  
**不要混用**：skill ≠ dan ≠ danskill。

| 概念 | 数据类型 | 主要 UI |
|------|----------|---------|
| **RC skill / LN skill** | 浮点（可带小数） | Skill **雷达** |
| **RC dan / LN dan** | 段位标签 / 段位图 | DualPanel **侧标题** |
| **danskill** | 段位类结果（格） | DualPanel **格子** |
| **Overall / Rating** | 浮点总分 | DualPanel **RC 列顶行**（LN 列不复用同一 Overall） |

---

## 表一 · Skill（技能指标 · 浮点）

雷达 Skill 模式会按键位与 LN 门控切换轴组；下列为**全部会出现的 skill 轴**。

| ID / 轴名 | 中文常用名 | 类别 | 出现场景 | 含义（白话） |
|-----------|------------|------|----------|--------------|
| `stream` | 切 / Stream | RC skill（Mina） | **4K** 雷达 | 单点流密度与连贯性（MinaCalc） |
| `jumpstream` | 滑切 / Jumpstream | RC skill（Mina） | **4K** 雷达 | 双押流（JS）难度 |
| `handstream` | 多切 / Handstream | RC skill（Mina） | **4K** 雷达 | 三押及以上流（HS）难度 |
| `stamina` | 耐力 / Stamina | RC skill（Mina） | **4K** 雷达 | 持续施压 / 耐力向难度 |
| `jack`（Mina `jackspeed`） | 叠 / Jack | RC skill（Mina） | **4K** 雷达 | 同列叠键速度向 |
| `chordjack` | 大叠 / Chordjack | RC skill（Mina） | **4K** 雷达 | 多键同时叠（chordjack） |
| `tech`（Mina `technical`） | 技 / Tech | RC skill（Mina） | **4K** 雷达 | 节奏/列变化等技术向 |
| `overall` | 综合 / Overall | Rating（非雷达轴） | DualPanel **RC Rating**；MSD/SSR 总分 | 总难度分，**不是**雷达一臂 |
| `chordstream` | 大切 / Chordstream | RC skill（图案 Overall） | **6/7/8K** 雷达 | 绿=玩家图案评分；黄=谱面带该标签则 **Overall MSD**（同算法） |
| `bracket` | 衩 / Bracket | RC skill（图案 Overall） | **6/7/8K** | 同上 |
| `delay` | 延迟 / Delay | RC skill（图案 Overall） | **6/7/8K** | 同上 |
| `stream`（图案桶） | 切 / Stream | RC skill（图案 Overall） | **6/7/8K** | 同上（雷达用图案桶，不用 Mina stream） |
| `jack`（Mina） | 叠 / Jack | RC skill（Mina） | **6/7/8K** 雷达 | 绿=玩家 SSR jack；黄=谱面 MSD jack |
| `tech`（Mina） | 技 / Tech | RC skill（Mina） | **6/7/8K** 雷达 | 绿=玩家 SSR tech；黄=谱面 MSD tech |
| `ln`（图案） | LN | 图案评分（非雷达轴） | Local Profile / 非图案键嫁接；**不进** 6/7/8K Skill 雷达 | 玩家在 LN 身份图上的 Overall-SSR 聚合；雷达 LN 见下方 LN skill |
| Hold | Hold | LN skill（结构） | LN 门控后的 Skill 雷达 | hold 占比（`holdRatio`） |
| Density | Density | LN skill（结构） | 同上 | LN 时间密度（`lnDensity`） |
| Overlap | Overlap | LN skill（结构） | 同上 | 叠 hold 压力（`lnOverlapPressure`） |
| Release | Release | LN skill（结构） | 同上 | 释放压力（`lnReleasePressure`） |
| Chord | Chord | LN skill（结构） | 同上 | LN chord 压力（`lnChordPressure`） |
| Hold P90 | Hold P90 | LN skill（结构） | 同上 | hold 时长 P90（毫秒量级，雷达上归一化） |
| LN General（subtype） | LN General | LN skill（7K 形状分） | **7K** 且分 ≥0.2 时**替换 Hold 轴** | 一般 LN 形状分（算法分，非单纯占比） |
| LN Inverse（subtype） | LN Inverse | LN skill（7K 形状分） | **7K** ≥0.2 时**替换 Overlap** | Inverse 形状分 |
| LN Release（subtype） | LN Release | LN skill（7K 形状分） | **仅 7K** ≥0.2 时**替换 Release** | 释放墙/释放形态分 |
| LN Tech（subtype） | LN Tech | LN skill（7K 形状分） | **7K** ≥0.2 时**替换 Chord** | tap-with-hold 等协调/tech 形状分 |

**6/7/8K Skill 雷达（RC）**：固定 **6 轴**（无 LN）= **4** 图案 Overall（chordstream/bracket/delay/stream）+ **2** Mina（jack/tech）；每轴绿黄同算法。LN 浮点见下方 LN skill 门控切换。

**LN skill 切换门控**（与 DualPanel ChartDan LN 半栏一致）：hold 物件数 **> 100**，或 `holdRatio` ≥ hub LN-primary（非 7K **0.45** / 7K **0.375**）。  
命名叫 **LN 结构 / LN feature**，不要叫「MSD LN」。

---

## 表二 · Danskill（段位技能 · DualPanel 格）

格子**名常驻**；段位图要有归档证据（玩家格 Clear quorum ≥ **4**；谱面格有 ChartDan stamp）才会亮。

| ID | 显示名 | 侧 | 键位布局 | 含义（白话） |
|----|--------|----|----------|--------------|
| `jack` | Jack | RC | **4K** 与 **6/7/8K** RC | 叠/jack 向过关证据归档格 |
| `tech` | Tech | RC | **4K** 与 **6/7/8K** RC | 技术/tech 向归档格 |
| `speed` | Speed | RC | **4K** 与 **6/7/8K** RC | 速度向；4K 偏 Stream 类 Mina，6/7/8K 多靠 **delay** 等 CSI 标签 |
| `stamina` | Stamina | RC | **仅 4K** RC | 耐力向归档格 |
| `stream` | Stream | RC | **6/7/8K** RC（非 4K） | 切/流归档格（替代 4K 的 stamina 位） |
| `lngeneral` | General | LN | DualPanel LN 列格名（各键布局常驻） | LN 一般向；**归档证据主要在 7K** |
| `lntech` | Tech | LN | 同上 | LN tech 向；归档主要在 7K |
| `lninverse` | Inverse | LN | 同上 | LN inverse 向；归档主要在 7K |
| `lnrelease` | Release | LN | 同上 | LN release 向；归档主要在 7K |

**侧汇总（不是格子，但是 DualPanel 上的段位）**：

| 名称 | 位置 | 含义 |
|------|------|------|
| **RC dan** | RC 列侧标题 | 常规侧段位估计（玩家 Clear 聚合 / 谱面 ChartDan RC 半栏） |
| **LN dan** | LN 列侧标题 | LN 侧段位估计；谱面半栏写入门控同 LN skill（hold>100 或 hub 占比） |

---

## 和上级页的关系

- 系统与维护入口：[Mania 技能系统](./Mania-技能系统-中文)
- 本页只做**名词与轴/格对照**；重算路径、FAQ 仍在上级页。
