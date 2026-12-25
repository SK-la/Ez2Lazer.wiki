# HUD 组件（中文）

[中文](./HUD-组件-中文) | [English](./HUD-Widgets-English)

Ez2Lazer 提供通用和 Mania 专用 HUD 组件，包括 Ez HUD 和 Yu HUD。

> [!IMPORTANT]
> 包含 Ez2Lazer 专用 HUD 组件的皮肤布局需要 Ez2Lazer。分享皮肤时请注明兼容性。

## 已实现能力
- **全局坐标滑条**与**等比缩放滑条**：皮肤编辑器里所有 EzHUD 组件可调位置，缩放约 0.01–10
- **主题系统**：支持多种字体主题和配色方案（EzEnumGameThemeName）
- **混合模式**：判定图、得分组件支持多种BlendingMode设置
- **动画效果**：连击计数器等组件支持自定义动画类型和参数
- **实时预览**：所有组件可在皮肤编辑器中实时预览和调整

## 通用规则集组件 (EzOsuGame/HUD)

### 核心显示组件
- **EzHUDHitResultScore**: 判定结果分数显示
  - 按 Ez2Ac 街机判定动画复刻的跳动缩放效果
  - 动画路径模板默认 `{result}/{000}`。留空走 [Skin 系统](./Skin-系统-中文) 的四层帧探测。写了模板就只查这一条，失败后再按资源名取一张单图，不再重走四层。先按当前 HitMode 的资源名探测，没有再用回退名。
  - **强制变形动画**默认开启。多帧在变形期间循环，结束时机由变形动画决定。变形模板与判定字体分开选：内置是手写压扁；其余项是该主题提取出的判定曲线，没有曲线时仍用手写压扁。关闭后按资源本身播放，播完即结束。
  - 支持多种HitMode（Lazer/Classic/EZ2AC/IIDX等）判定分类的模版命名，以及动态降级寻找贴图。
  - 支持全连特效（FullComboEffectEnabled）
  - 可调节混合模式（HitResultBlendModeSetting）
  - 皮肤编辑器左侧 judgement 预览写入本组件的主题，不改全局 GameTheme。

- **EzHUDScoreCounter**: 分数计数器
    - 支持主题字体选择（ThemeName）
    - 可调节透明度（AccentAlpha: 0-1）
    - 支持标签显示开关（ShowLabel）
    - 可配置强调色（AccentColour）

- **EzHUDAccuracyCounter**: 准确率计数器
    - 支持最多4个独立显示槽位：Standard/Classic/MaximumAchievable/MinimumAchievable/None
    - 可配置字体类型
    - 有完美复现的 Stable Mania Accuracy 显示。

- **EzHUDRadarPanel**: 雷达图面板
    - 显示谱面参数六边形图
    - Metadate模式：BPM、星级、CS、OD、HP、AR
    - Xxy模式：Mania专用，基于 XxySR星级 算法，显示其中的难度系数。其中Bracket指代标准难度系数，可以表示难度分布的均匀度。
    - PS模式：Mania专用，基于 PS 键型Mod 算法，显示PS键型Mod概念的键型系数，并具有相对值和绝对值(相对值转系数 × xxySR星级)两种模式。
    - **Skill 模式**：Mania 专用，显示玩家 SSR / 图案技能轴（与 Xxy/PS 不同；详见 [Mania 技能系统](./Mania-技能系统-中文)）
    - 可配置背景色和轴线颜色
    - 支持选曲界面和游戏内显示

- **EzHUDDanDualPanel**: Mania 段位 DualPanel
    - RC | LN 双侧段位标题 + skillset 格（jack/tech/speed/…）
    - 选歌分析楔形与 HUD 共用；图侧 ChartDan 只读 Realm
    - 格为空常因 clear quorum（&lt; 4），见技能系统专页

- **EzHUDSpritePlus**: 增强精灵组件
    - 支持动态资源加载
    - 可配置修改路径（ModifyPath）
    - 支持帧模板（FrameTemplate）
    - 资源路径不再限定特定文件扩展名
    - 适用于自定义动画和特效
    - 可匹配 BPM，并跟随最终播放速率（含变速 mod）

## EzV2 结算 HUD

- 开启 **Ez 结算版本 V2**（`设置 -> Ez`）后，单人结算使用可分页的 EzV2 界面：首页可放成绩、评级、游玩记录等组件，次页可放血量、偏移、NPS 等分析图。
- 皮肤编辑器场景库新增 **结算 V2** 预览；编辑时可临时翻页，缩放会保持选歌/底栏一致并在退出后还原。
- 新增/迁入组件包括：**EzResultsRankHud**（Dark Core 评级）、**ArgonScorePanelList**（游玩记录）、**EzHUDNpsProgress**（NPS/SV 进度，亦可用于选歌楔形）、各类 **EzResults\*** 分析图（血量、偏移、判定分布等）。详见游戏内 HUD 列表与皮肤编辑器左侧库。
- 假设环境快照用于结算编辑器预览与部分分析图重算，不影响正式游玩成绩。

## 轨道滑块与结算偏移

- Ez 轨道滑块支持左右拖动调整数值，单击重置。
- 结算页底部新增 **HitResult Offset** 控件，可拖动调整偏移并单击恢复默认值。

## Mania规则集组件 (EzMania/HUD)

专为 osu!mania 规则集设计的HUD组件，支持多种HitMode和判定系统。

### 核心显示组件
- **EzHUDComboCounter**: 连击计数器
  - 可配置 缩放、跳动 动画效果类型
  - 连击位移按字形缩放后再播，避免原图像素直接套在缩小后的数字上
  - 支持外部自定义资源
  - 连击数字和连击标题各自有动画模板。改全局 GameTheme 时，能对上名字的模板会套到这两个组件上。皮肤编辑器左侧 combo 预览同时写入这两个组件的字体主题。

- **EzHUDComboTitle**: 连击标题显示
  - 用来实现类 O2Jam 的连击标题显示
  - 可配置 缩放、跳动 动画效果类型
  - 支持外部自定义资源

- **EzHUDKeyCounterDisplay**: 按键计数器
  - 自动适配列宽和特殊键比例，创建时会直接按stage面板总宽度创建，并适配设置变化。
  - 默认高度对齐 Mania 判定线。

- **EzHUDHitTimingColumns**: 判定时间柱状图
  - 自动适配列宽和特殊键比例，创建时会直接按stage面板总宽度创建，并适配设置变化。
  - 按列显示判定偏移量，使用细线移动来表示
  - 可配置最小判定结果（MinimumHitResult）
  - 支持标记高度调节（MarkerHeight）

- **EzHUDHitTiming**: 判定时间指示器
  - 显示 早/晚 的判定偏移ms数值和文本。
  - 数字字体可配置（NumberFont）
  - 文本字体可配置（TextFont）
  - 支持单独显示Early或Late

- **O2JamPill**：用于O2Jam HitMode 显示药丸💊的专用特殊组件。
  - 支持切换多种图标，如药丸、表情、点赞等

- **EzHUDCamera**：本地摄像头预览。`设置 -> 试验功能 -> 启用摄像头 HUD` 默认关闭；关闭时不枚举设备、不打开摄像头、不上传画面。打开后皮肤里的摄像头组件才工作。可分物理/虚拟来源，并调节对焦、曝光、白平衡、目标帧率和圆角。当前平台没有摄像头后端时不会出画。 

## 角逐相关组件 (EzScoreRace)

角逐组件属于 [新架构说明 - 角逐服务](./角逐服务-中文)，提供**本地多成绩实时对比**能力。选歌界面预加载历史成绩后，游戏中通过以下组件实时对比当前局和历史 ghost。

### 组件列表

- **EzHUDScoreCompareBars**: **三柱 HUD** — BMS 风格的三柱分数对比
  - 当前局 + 两条按对比条件选出的历史 ghost
  - 每个 bar 可绑定不同排序指标：总分 / ACC / MaxCombo / Miss 数 / 理论最高分
  - 支持方向切换（向上/向下）、亚克力背景模糊
  - 每帧自动查询时间线，游戏暂停时 ghost 自动冻结

- **EzHUDScoreRaceLeaderboard**: **排行榜** — 多 ghost 列表
  - 最多显示 10 条历史成绩
  - 支持按模组过滤（仅同模组 / 全部）
  - 排序指标可配置：理论分 / 总分 / ACC / Combo / Miss 数

### 架构背景（三柱说明）

三柱 HUD 和排行榜共同依赖「时间线 + 角逐」双层服务：

| 层面 | 职责 | 关联文档 |
|---|---|---|
| **时间线服务** | 把历史成绩变为可 O(log n) 查询的快照数组，包含子帧补偿 | [时间线服务](./时间线服务-中文) |
| **角逐服务** | 选歌界面预加载、缓存管理、暴露 ghost 状态给 HUD | [角逐服务](./角逐服务-中文) |
| **HUD 组件** | 绑定 ghost 后每帧按游戏时钟驱动显示 | 本文 |

**三柱的「三」**：第一个柱是当前局的实时表现，第二、三个柱是按配置指标（如最高分、最高 ACC）选出的历史 ghost。玩家无需联网即可看到「自己现在比上次好还是差」。

### 使用入口
- `设置 -> HUD` 中启用「三柱对比」或「排行榜」
- 皮肤编辑器内调整位置、柱高度/宽度/圆角
- 游戏中 `Ctrl+F10` 打开皮肤编辑器实时调整

## 使用入口
- `设置 -> HUD` 页面配置HUD组件
- 皮肤编辑器内 HUD 项进行可视化调整
- 游戏中按 `Ctrl+F10` 打开皮肤编辑器实时编辑

## 注意事项
- 不同 HitMode 下会自动过滤无效判定类型显示
- 部分组件仅在特定规则集下生效
- 建议在游戏暂停状态下调整HUD布局
- 三柱 HUD 和排行榜仅支持 Mania 规则集，其他规则集默认禁用
