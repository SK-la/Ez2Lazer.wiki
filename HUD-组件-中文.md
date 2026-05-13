# HUD 组件（中文）

[中文](./HUD-组件-中文) | [English](./HUD-Widgets-English)

## 简介
这里新增了许多HUD组件，包括 Ez HUD、Yu HUD 等。
主要包含了通用组件和Mania专用组件。

> **注意**：这些是Ez2Lazer专属HUD组件，原版lazer是无法读取识别的，可能引起整个json配置文件出错。
> 
> 分享Ez2lazer导出的皮肤时，请注明这一点。

## 已实现能力
- **全局坐标滑条**：所有EzHUD组件支持在皮肤编辑器中通过滑条精确调整位置
- **主题系统**：支持多种字体主题和配色方案（EzEnumGameThemeName）
- **混合模式**：判定图、得分组件支持多种BlendingMode设置
- **动画效果**：连击计数器等组件支持自定义动画类型和参数
- **实时预览**：所有组件可在皮肤编辑器中实时预览和调整

## 通用规则集组件 (EzOsuGame/HUD)

### 核心显示组件
- **EzHUDHitResultScore**: 判定结果分数显示
  - 按 Ez2Ac 街机判定动画复刻的跳动缩放效果
  - 可配置动画帧模板（AnimationFrameTemplate）
  - 支持多种HitMode（Lazer/Classic/EZ2AC/IIDX等）判定分类的模版命名，以及动态降级寻找贴图。
  - 支持全连特效（FullComboEffectEnabled）
  - 可调节混合模式（HitResultBlendModeSetting）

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
    - 可配置背景色和轴线颜色
    - 支持选曲界面和游戏内显示

- **EzHUDSpritePlus**: 增强精灵组件
    - 支持动态资源加载
    - 可配置修改路径（ModifyPath）
    - 支持帧模板（FrameTemplate）
    - 适用于自定义动画和特效
    - 可匹配BPM同步动画速度

## Mania规则集组件 (EzMania/HUD)

专为 osu!mania 规则集设计的HUD组件，支持多种HitMode和判定系统。

### 核心显示组件
- **EzHUDComboCounter**: 连击计数器
  - 可配置 缩放、跳动 动画效果类型 
  - 支持外部自定义资源

- **EzHUDComboTitle**: 连击标题显示
  - 用来实现类 O2Jam 的连击标题显示
  - 可配置 缩放、跳动 动画效果类型
  - 支持外部自定义资源

- **EzHUDKeyCounterDisplay**: 按键计数器
  - 自动适配列宽和特殊键比例，创建时会直接按stage面板总宽度创建，并适配设置变化。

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

## 使用入口
- `设置 -> HUD` 页面配置HUD组件
- 皮肤编辑器内 HUD 项进行可视化调整
- 游戏中按 `Ctrl+F10` 打开皮肤编辑器实时编辑

## 注意事项
- 不同 HitMode 下会自动过滤无效判定类型显示
- 部分组件仅在特定规则集下生效
- 建议在游戏暂停状态下调整HUD布局
