# BMS 规则集（中文）

[中文](./BMS-规则集-中文) | [English](./BMS-Ruleset-English)

BMS 规则集支持加载和游玩 `.bms`、`.bme`、`.bml` 与 `.pms` 格式的外部曲库。

它依赖 Ez2Lazer 的扩展接口（外部曲库同步、分析写回、键音预览与规则集扩展），因此需要使用 Ez2Lazer 对应版本。

## 设置

### 设置入口

- `设置 -> BMS`：曲库路径与 BMS 相关行为设置；含 **Backbeat 曲库** 开关、存储路径、`构建 BMS 分析库`、`打开 BMS 曲库设置向导`。
- `设置 -> Ez`：分析与扩展行为开关（影响 xxySR、分析展示）。
- **BMS 专用选歌（表 / Qwilight 布局）**：主菜单 BMS 入口统一进入此界面。三栏（难度表·文件夹·过滤 | 曲目列表 | 详情）；左栏可在本地曲库、难度表与 **Backbeat** 之间切换；footer `刷新曲库`、`构建分析库`、`添加表 URL`、`打开表目录`。

### Backbeat 只读曲库
- 以只读方式打开本机 Backbeat 存储（可自动发现或手动指定目录），按流读取 bundle，**不写入** Backbeat 数据库与素材。
- 每个 bundle 在本地 Realm 中投影为**独立谱面**（不合成谱包），用于选歌、预览、游玩与成绩锚定；与本地 BMS 谱面按**内容哈希**（SHA-256，回退 MD5）共用成绩。
- 关闭 Backbeat 开关会移除已同步的 Backbeat 条目；已打开的选歌界面会即时更新。

### 难度表（与收藏夹独立）
- 表数据存放在游戏存储目录下的 `EzBMS/tables/`（`.bmt` 或 beatoraja 兼容 JSON），**不**写入 osu 收藏夹，也**不**与 Raja `FAVORITE` SQL 过滤混用。
- 导入方式：
  - 设置 / 专用选歌页的 **同步内置表**（拉取内置目录中的常见 SP/DP/PMS 表 URL）；
  - 把文件放入 `EzBMS/tables`；
  - 或在专用选歌页搜索框粘贴表 URL 后点 `添加表 URL`。
- 匹配依赖谱面**内容** MD5/SHA256。升级后请至少执行一次 `刷新曲库`。未安装谱显示「未导入」；若表条目带下载链接，可用 footer `打开下载` / 键 `D` / Enter 打开发布页（**不**托管或分发 BMS 本体）。

### 推荐设置顺序
1. 在 `设置 -> BMS` 通过 `打开 BMS 曲库设置向导` 添加一个或多个 BMS 曲库根目录（也可在向导外维护路径列表）。
2. 进入任一 BMS 选歌页执行 `刷新曲库`（扫描并同步元数据；同时写入内容 hash）。
3. 在 `设置 -> BMS` 或专用选歌页执行 `构建 BMS 分析库` / `构建分析库`（生成/更新星级、xxySR、KPS 等数据）。
4. （可选）导入难度表后，在专用选歌左栏进入「难度表 → 等级 → 曲目」。
5. 切换多张谱面，确认可加载且指标正常显示。

### 初始化注意事项
- 路径变化后建议重新 `刷新曲库`。
- 合并上游/rebase 后建议按顺序执行：`刷新曲库` -> `构建 BMS 分析库`（或 Raja 页的 `构建分析库`）。
- 若手动迁移数据目录，先备份 `realm/sqlite` 文件再重建索引。

## BMS 曲库路径配置后的文件管理框架
完成 **BMS 曲库设置向导**（或等价路径配置）后，系统会把磁盘曲库转换为统一元数据，供选歌、难度与进局共用。核心流程是：**扫描 -> 同步 -> 加载**。

```mermaid
flowchart LR
  pathSetup[PathSetup] --> scanIndex[BMSBeatmapManagerScan]
  scanIndex --> realmSync[BMSOsuLibrarySynchronizerSync]
  realmSync --> realmMeta["RealmMetadata extSet FilesMap"]
  realmMeta --> workingBeatmap[WorkingBeatmapCacheLoad]
  workingBeatmap --> decoder[BMSBeatmapDecoder]
  decoder --> panelAndPlay[SongSelectPanelAndGameplay]
```

### 用户视角
- 路径会被扫描并建立索引。
- 索引会同步为可被游戏读取的谱面集与文件映射。
- 选歌切换、难度计算、进局读取都基于同一套映射。

### 开发者视角（简要）
- 扫描层：`BMSBeatmapManager` + sqlite 索引。
- 同步层：`BMSOsuLibrarySynchronizer` 写入 Realm（`ext:set`、`ExternalContentRoot`、`Files` 相对路径）。
- 加载层：`BeatmapManager.GetWorkingBeatmap` -> `WorkingBeatmapCache` -> `ExternalBeatmapCompositeFileStore` -> `Decoder`。

## 共用的 Mania 功能

### 直接复用 mania 的部分
- 难度计算主链路（mania difficulty path）。
- 判定/计分链路中的 mania 基础组件（BMS 在此基础上做规则集扩展）。
- 需要共享流程时，BMS 谱面会转换为 mania 结构。

### BMS 特有部分
- 外部曲库路径与文件映射同步。
- 键音/背景音事件处理。BMS **没有独立主音轨**：通道 `01` 的 BGM 与音符键音都是「按时间触发的采样」，所谓“主音频”只是 BGM 事件在时间轴上的整体效果。进局时由 `BmsKeysoundManager` 呈现：`Prepare` 把整批采样解码交给后台线程（`PreloadTask`），进局加载页与选歌预览**等待该任务完成**而不是阻塞更新线程，运行时按事件触发；谱面的 BGM 事件同时会被合并进故事板音频层 `BMSBackgroundSamples`。
- 旧谱文字编码探测（UTF-8 / GBK(936) / Shift-JIS(932) / 系统 ANSI）：标题、艺术家与 `#WAV`/`#BMP` 文件名的解码结果必须与磁盘上的真实文件名一致，否则键音会静默丢失。判定按证据强弱排序：先看谱面引用的媒体文件在哪种解码下**真实存在**，再看误解码指纹（把 GBK 当 Shift-JIS 读会把中文整片变成半角片假名与私用区字符），最后才看系统代码页偏好。因此中文系统上 GBK 谱面优先按 936 解码。
  - 已知局限：中文系统上，若日文 Shift-JIS 谱面的 `#WAV` 全是纯 ASCII，则缺少可判别证据，会按系统代码页 936 解码（此时若文件名是日文或解码结果出现误解码指纹，仍会正确选择 932）。
- BMS 规则集侧分析聚合（xxySR/KPS 等）。

## 常见问题与处理方案
### 1) 切歌报 `file xxx not found on disk at expected location`
**现象**：切歌时报文件找不到（常见哈希路径日志）。  
**原因**：文件映射未更新、索引陈旧，或目录结构改变。  
**处理步骤**：
1. 在 BMS 选歌页执行 `刷新曲库`。
2. 再执行 `构建 BMS 分析库`（设置或 Raja 选歌页）。
3. 仍异常时检查根目录是否存在、子目录是否被移动/重命名。

### 2) 刷新曲库失败（Realm / 同步异常）
**现象**：刷新失败并出现 `RealmResultsVisitor`、`NotSupportedException`、`NotImplementedException` 等。  
**原因**：接口变更后旧二进制或同步查询与当前版本不一致。  
**处理步骤**：
1. 完整重新构建并确认运行的是最新版本。
2. 重新 `刷新曲库`，观察导入/跳过统计日志。
3. 若仍失败，提供完整堆栈（含文件与行号）定位问题。

### 3) 只有 xxySR，没有官方星级
**现象**：xxySR 正常，但官方星级为空或难度计算报错。  
**原因**：谱面加载链路或难度链路未正确进入 mania 复用路径。  
**处理步骤**：
1. 执行 `刷新曲库` 与 `构建 BMS 分析库`。
2. 切换多张谱面并检查是否仍有 `Failed to calculate beatmap difficulty`。
3. 若仅少数谱异常，优先检查该谱目录结构和资源完整性。

### 4) 选歌挂机时任务堆积（scheduler pending）
**现象**：性能日志显示 pending task 持续堆积。  
**原因**：预览调度压力或频繁切歌。  
**处理步骤**：
1. 确认版本已包含预览调度限流修复。
2. 退出并重新进入 BMS 选歌页观察是否恢复。
3. 持续复现时附完整性能日志片段反馈维护者。

### 5) 进局听到音符声但没有 BGM，或标题/曲名出现乱码
**现象**：进入游戏后听不到 BGM（“主音频”），选歌预览也可能无声；日文谱面标题、艺术家或键音文件名显示为乱码（常见于「日文看着正常、中文全乱」）。
**原因**：BMS 谱面多为旧编码，中文曲库以 GBK(936) 与 UTF-8 为主。若键音未预加载，或编码探测结果与磁盘文件名不一致，采样查找会失败而静默跳过；旧版本已写入 Realm 的乱码元数据也只能靠重新扫描纠正。把 GBK 文本按 Shift-JIS 解码时，中文会变成半角片假名（形似日文）——这类谱面在按新判定重新扫描后会恢复。
**处理步骤**：
1. 执行 `刷新曲库`：升级后首次扫描会重解析**所有**旧版本写入索引的谱面（索引里记录的解析版本不一致即强制重解析），把已导入的标题/艺术家/文件名按新的编码判定重写；这次会比平时的增量扫描慢，之后恢复增量。
2. 确认 `设置 -> BMS` 中 `AutoPreloadKeysounds` 处于开启（关闭时仍可发声，但每次查找会即时读盘，进局/预览可能出现卡顿）。
3. 若仅个别谱无声，检查其 `#WAV` 指向的文件是否真实存在于谱面目录（含大小写与子目录 `WAV/`、`RES/`）。
4. 仍异常时附上该谱文件名与 `[BMS]` 前缀的运行日志反馈维护者。

## 维护建议（合并上游/rebase 后）
建议每次合并后执行最小回归：
1. `刷新曲库`（确认同步完成且无异常）。
2. `构建 BMS 分析库`（确认分析流程完成）。
3. 切换多张谱面（确认可加载，官方星级与 xxySR 同时正常）。
