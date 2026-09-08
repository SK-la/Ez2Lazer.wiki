# Mania 判定框架（中文）

[中文](./Mania-判定框架-中文) | [English](./Mania-Judgement-Framework-English) | [架构总览](./新架构说明-中文)

## 它是什么

Mania 判定框架将「判定逻辑」从 Mania 规则集的计分链路中剥离为一套 **可插拔的策略注册表**。每条 HitMode 对应一组独立的单点判定策略（`IManiaNoteJudgementStrategy`）和长条判定策略（`IManiaHoldJudgementStrategy`），框架在运行期根据玩家当前选择的 HitMode 自动切换。

## 和官方 lazer 的差异对比

| 方面 | 官方 lazer | Ez2Lazer 判定框架 |
|---|---|---|
| 判定逻辑组织 | 内嵌在 DrawableManiaNote + JudgementProcessor 中 | **策略注册表**：IManiaHitModeJudgement → Note + Hold 两路策略独立注册 |
| 切换 HitMode | 需要改代码或换规则集 | **运行时热切换**，计分器和 HUD 自动联动 |
| BMS 系列 | 不支持（无 BMS 判定语义） | BmsHitModeJudgement：None→P→G→Gd→B→Po→KPo 七级 + 空判路由 |
| O2Jam | 不支持 | O2HitModeJudgement：Cool→Good→Bad→Miss + Pill 药丸系统，连击升级 Perfect |
| EZ2AC | 不支持 | Ez2AcHitModeJudgement：Kool→Cool→Good→Miss→Fail + LN 16 分 tick 推 combo（无尾松手窗） |
| Malody | 不支持 | MalodyHitModeJudgement：Best→Cool→Good→Miss，含 LN 释放逻辑（尾 Ignore） |
| 判定优先级 | 固定（最早 note 优先） | 三种可选：**最小时差 / Combo 优先 / 最早 note 优先** |
| 滚动速度 | 仅固定速度模式 | 四种：40速通配 / 到默认判定线 ms / 到实际判定线 ms / 到底部 ms |

## 已支持的 HitMode

| HitMode | 判定级 | 特色机制 |
|---|---|---|
| Lazer | Marv→Perf→Great→Good→... | 官方判定的 Ez 侧复刻版 |
| Classic | 1st→2nd→3rd→... | 官方 Classic 的 Ez 侧复刻版 |
| EZ2AC | Kool→Cool→Good→Miss→Fail | LN：头定品质 + 16 分 tick 只推 combo；尾无松手判定 |
| O2Jam | Cool→Good→Bad→Miss | Pill 药丸系统：连续命中积满药丸数 → 升级为 Perfect |
| LR2 HD | None→P→G→Gd→B→Po→KPo | BMS 非对称区间 + 空判路由到 KPoor |
| IIDX HD | 同上 | 同上，HD 判定窗 |
| Raja NM | 同上 | 同上，NM 判定窗 |
| Malody E | Best→Cool→Good→Miss | LN 尾 Ignore（无松手窗），与街机 tick 模型不同 |
| Malody B | 同上 | 同上，B Judge 判定窗 |

## EZ2AC 长条（LN）口径（7th 2.0+ / 街机对齐）

对照 [namu.wiki EZ2AC 判定与分数](https://namu.wiki/w/EZ2AC%20%EC%8B%9C%EB%A6%AC%EC%A6%88/%ED%8C%90%EC%A0%95%EA%B3%BC%20%EC%A0%90%EC%88%98%EC%B2%B4%EA%B3%84)；以下为本项目实现口径。

| 项 | 行为 |
|---|---|
| Tick 网格 | 从头时刻起按当前拍长 **1/16** 生成（变 BPM 跟随局部拍长）；尾端 exclusive |
| 头 | 可判定；现代软化仅 **Cool→Kool**（不再 Good→Cool / Miss→Good） |
| 按住 | 成功 tick → 只 **combo++**（`SliderTailHit`），**不计入** Kool/Cool/Good/Miss/Fail 基础判定档与 ACC 分值 |
| 中途松 | 之后 tick 完结但不涨 combo（`IgnoreMiss`）；**不断 combo** |
| 再抓 | 进入 RecoverGood，之后 tick 再涨 combo |
| 尾端 | **无松手窗**；尾为 Ignore；持满不松不会 Fail |
| 断连 | 仅 **Fail**（及显式 ComboBreak）断 combo；**Miss（Meh）不断**（与部分 namu 文案「MISS/FAIL 都失败」不同，以本项目为准） |
| 音效 | 仅头播 note 键音；tick 不播 |
| 与 Malody | Malody LN 也是尾 Ignore，但 **没有** 16 分 tick 推 combo |

## 对玩家意味着什么

- 切换 HitMode 不再是「换个皮肤」——框架在背后替换了整个判定的数学规则
- O2Jam 模式下的 Pill 药丸累积后自动将判定升级为 Perfect，打起来手感更「爽」
- EZ2AC 的 LN 按街机 16 分 tick 推 combo（不计判定档、无尾松手），Miss 不断连、Fail 才断
- BMS 系列的空判路由到 KPoor 符合 LR2/IIDX 的习惯，不会因为漏键意外吃到 Bad

## 对开发者的关键概念

- **注册表**：`ManiaJudgementRegistry` 是核心入口，根据 `EzEnumHitMode` 返回对应的 `IManiaHitModeJudgement`
- **两路分离**：`IManiaNoteJudgementStrategy` 处理单点/头部判定；`IManiaHoldJudgementStrategy` 处理长条尾判（含 HoldBreak 检测）
- **判定状态**：`ManiaReplayJudgementState` 在 Session 内跨输入事件追踪可变状态（如 O2 的 Pill 计数器）
- **列布局**：`EzStageDefinitionExtensions` 独立管理列映射和分隔符，不耦合判定逻辑

## 相关链接

- [判定与血量参数表](./HitMode-&-HealthMode-Tables)
- [HitResultScore 分值表](./HitResultScore-Tables-中文)
- [HUD 组件 - Mania HUD](./HUD-组件-中文#mania规则集组件-ezmaniahud)
