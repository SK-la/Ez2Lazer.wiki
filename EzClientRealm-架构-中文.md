# Ez Client Realm 架构（单文件扩展）

> **状态**：架构约定 / 逐步落地  
> **核心**：继续用现有 **`client.realm`**（或 `client_{上游标签}.realm`），**不**另建第二份 `.realm` 给游戏运行时。

## 原则（修订）

1. **一个 Realm 文件**：Ez2Lazer 仍通过现有 [`RealmAccess`](../../osu/osu.Game/Database/RealmAccess.cs) 打开 `client.realm`，谱面/成绩/收藏与官方模型同库。
2. **扩展官方模型**：在 `BeatmapInfo`、`ScoreInfo` 等上增加 Ez 持久化字段（或少量新 `RealmObject`），部分原 SQLite 数据迁回此文件。
3. **降低进程内兼容**：不要求官方 osu!lazer 能打开 Ez 改过的库。与官方 **共用 `files/`**，但 **各 exe 各有一份 `client.realm`**；Ez 导入后官方库常缺表行，由 **[EzRealmSyncTool-中文.md](EzRealmSyncTool-中文.md)** 做双库 Diff、补索引（非游戏内双开两库）。
4. **双版本号**（见下）：上游标签 vs Ez 真实 migration 版本。

## 双版本号（同一文件）

| 名称 | 示例 | 何时变化 |
|------|------|----------|
| **`RealmAccess.schema_version`** | `52` | 与 ppy 上游一致（变量名不改）；**仅**合并上游时更新 |
| **`RealmAccess.EZ_REALM_SCHEMA_VERSION`** | `12` | Ez 专用；每次 Ez 加持久化字段时 +1 + `applyEzMigrationsForVersion` |
| **磁盘 Realm 版本号** | `52012`（= schema_version×1000+EZ） | Realm SDK 写入 |

加字段但不提高 `EZ_REALM_SCHEMA_VERSION` → **禁止**（Realm 无法打开）。

当前上游对齐标签：`2026.1117.0-lazer`（含上游 `schema_version` 52 / `RealmOnlineAsset`）。当前发行的磁盘 Realm 仍为 `52012`，没有新增 Ez schema 迁移。

**Ez v12**：`BeatmapInfo` 侧星级/PP 等收口进嵌入式 `EzRatingData`；玩家技能聚合落库（wire #272）在既有 `EzPlayerDanSkillsetValue` 等模型上继续扩展。

## 数据落点（混合）

| 数据 | 落点 |
|------|------|
| Mania 成绩 HitMode / HealthMode | **`ScoreInfo` 扩展列**（Step 1 试验） |
| Tag | **`BeatmapInfo.HasVideo?` / `HasStoryboard?`**（`null=未计算`） |
| 基线 xxySR | **`BeatmapInfo.XxyStarRating`**（Step 2b，已完成）；勿占用 `StarRating` |
| 基线 PP（满分） | **`BeatmapInfo.PerformancePoints`**（Step 2c）；`BeatmapUpdater` 写入 |
| Mania Skills / ChartDan | **`EzBeatmapChartSkillInfo` / `EzBeatmapChartDan` / `EzPlayerDanSkillsetValue` 等**（Ez v8–v10）；选歌 DualPanel / 雷达只读 Realm。玩家面见 [Mania 技能系统](./Mania-技能系统-中文) |
| mod 变体 xxy / PP / SongsBranch | **分支 SQLite** |
| kps_avg/max、kps_list、KPC | **主 analysis SQLite v8**（`ez-analysis_v8.sqlite`；仅 kps + mania 列统计；v8 起 KPC 列统计为 dense，末尾空列补 0 到真实 N） |
| Dan clear / axis play 证据 | **`ez-local-profile.sqlite`**（与 Realm 技能摘要配合；非第二份 `client.realm`） |

Tag / xxySR **不走** `BeatmapDifficultyCache`；对齐 **`BeatmapUpdater` 写 `BeatmapInfo`** + UI 直读（同 `StarRating`）。`EzAnalysisCache` 瘦身后只负责 kps/KPC 与 mod 动态重算。

### xxy 能力：规则集声明，sqlite 只消费

| 层级 | 职责 |
|------|------|
| **`IEzXxyStarRatingSupport`**（由 `Ruleset.CreateEzAnalysisProvider()` 返回的 provider 实现） | 声明规则集是否支持 xxy；`SupportsXxyStarRating(IBeatmap)` 决定单谱是否可算 |
| **`BeatmapInfo.XxyStarRating`** | 基线 xxy 持久化（`BeatmapUpdater` 写入） |
| **排序/分组「xxy SR」** | 下拉项；直接读 Realm `XxyStarRating` 基线（无 mod），与 Ez分析过滤无关 |
| **`Ez2Setting.EzAnalysisFilter`** | 仅分支曲库：开启后 **xxy SR** 相关操作改用分支 sqlite xxy（替代 Realm），不影响官方难度 |
| **`Ez2Setting.EzAnalysisSqliteEnabled`** | analysis sqlite 预热与 PP 等消费端 |
| **analysis sqlite** | 主库：kps/KPC、mania 列统计；**不**存 tag / 基线 xxy / 基线 PP。分支库仍存 mod 变体 xxy 与 PP |

新规则集支持 xxy：在对应 `IEzAnalysisProvider` 上实现 `IEzXxyStarRatingSupport`，勿在 sqlite 层写 `OnlineID == n` 判断。

```mermaid
flowchart TB
  EzGame["Ez2Lazer"]
  Realm["client.realm\n官方模型 + Ez 扩展列"]
  Sqlite["ez-analysis sqlite\n大表/分支"]
  Files["files/ 等\n两客户端共用"]
  OfficialRealm["官方 client.realm\n官方 exe 专用"]
  Tool["EzRealmSyncTool\n补双库行差异"]
  EzGame --> Realm
  EzGame --> Sqlite
  EzGame --> Files
  OfficialRealm --> Files
  Tool <-->|"Ez↔官方 diff"| OfficialRealm
  Tool <-->|"Ez↔官方 diff"| Realm
```

## 落地阶段

1. **Step 1**（已完成）：`ScoreInfo` 持久化 `ManiaHitMode` / `ManiaHealthMode`。
2. **Step 2a**（已完成）：Tag → `BeatmapInfo`；`BeatmapUpdater` 写入；UI 直读 Realm。
3. **Step 2b**（已完成）：`XxyStarRating` → `BeatmapInfo`；Carousel/Panel 直读；排序/分组 **xxy SR** 下拉项；**Ez分析过滤** 仅切换分支 sqlite xxy。
4. **Step 2c**（已完成）：`PerformancePoints` → `BeatmapInfo`；主 analysis sqlite **停写停读** 基线 PP；分支库保留 mod PP。
5. **Step 3**（进行中）：`BackgroundDataStoreProcessor` 启动按需回填 tag/xxy/PP 到 Realm（字段级补算、分批执行）；analysis 主库 **停写停读** tag、基线 xxy、基线 PP。
6. **Skills（已落地）**：Ez v8–v10 写入 ChartSkill / ChartDan / PlayerDan skillset；选歌 DualPanel 与雷达以 Realm 只读为主，重算走 Local Profile。详见 [Mania 技能系统](./Mania-技能系统-中文)。
7. **持续**：主 analysis SQLite v7 留 kps/KPC/mania 列统计；mod 分支 xxy/PP 留分支库。
8. **另立项**：同步工具。

## 版本

| 日期 | 说明 |
|------|------|
| 2026-05-26 | 初稿 |
| 2026-05-26 | **更正**：单文件扩展，取消「双 .realm 运行时」方案 |
| 2026-05-27 | 主 sqlite v7：移除 tag/xxy/PP 列；自 v6 迁移 kps 数据 |
| 2026-05-27 | Tag 改为 `bool?` 三态；本地优先补算 + 在线仅当前选中谱集轻量补全（限流） |
| 2026-07 | 上游 `schema_version` → `52`（`RealmOnlineAsset`） |
| 2026-09 | Ez v6–v10：Ruleset xxy 版本戳、外部托管路径规范化、Mania Skills / typed ChartSkill / ChartDan |
| 2026-09-11 | 合并上游 `2026.911.0-tachyon`；磁盘版本口径 `52010` |
| 2026-11-02 | 合并上游 `2026.1026.0-lazer`；Ez 皮肤编辑器与 Aspire 等大版本 |
| 2026-11-15 | 合并上游 `2026.1115.0-lazer`；Ez v12、`52012`；玩家技能落库与 Mina 域 ABCD 命名整理 |
