# CommunityMod 模组（中文）

[中文](./Community-Mod-中文) | [English](./Community-Mod-English)

## 简介
CommunityMod 是由社区贡献的扩展模组集合。这些模组由开发者社区提交、维护，持续增加新特性。

## 贡献者(YuLiangSSS/HeavenUsurper) Mod
以下Mod由[YuLiangSSS](https://github.com/YuLiangSSS)([osu! Profile](https://osu.ppy.sh/users/15889644))开发，经过了我的算法优化和代码重构。
由于文件没有经过PR，因此git上没有他的提交记录，在此处注明原作者。

### Judgments Adjust
自定义判定系统模组
- 支持自定义 Perfect/Great/Good/Ok/Meh/Miss 的打击范围（精度 0.1ms）
- 支持自定义各判定等级的分数比例
- 支持独立开启/关闭打击范围和分数比例功能

### LN Judgement Adjust
长条音符判定调整模组
- 支持独立控制长条主体（Body）判定开关
- 支持独立控制长条尾部（Tail）判定开关
- 支持多种判定组合模式，优化音画同步体验

### NtoM - Nk to Mk Converter
键数转换模组
- 支持不同键数之间的转换
- 每轮加列后用 NoteCleanup 清重叠，不再把重叠 note 挪到别的列
- 1/8 拍只放宽长条头；单点和换列仍按 1/4 拍删，避免加键后密度翻倍

### TI - True Inverse
- 把普通 note 焊成长 note，把长 note 变成空隙
- 可调最短面长、面尾空隙、防小叠，单位为节拍或毫秒
- 短于最短面长的长 note 当作普通 note

### NtMA - Nk to Mk Converter Another
增强版键数转换模组
- 支持更智能的音符分布算法
- 支持长条音符的特殊处理

> **Cleaner（原 CL/MC）已移除**，谱面音符清理请使用 LA Mod **NC - NoteCleanup**。

### EXT - Extend Keys
Mania 扩展键数 Mod（社区贡献 @zzzzv）
- 在不变换谱面语义的前提下扩展可视/ playable 键数
- 与转 key 类 Mod 搭配时注意 **处理顺序**

### NJ - New Judgement
新判定系统模组
- 支持基于 BPM 的动态判定窗口
- 支持自定义判定分割参数

### NA - Note Adjust
音符调整模组
- 支持种子控制的随机化
- 支持调整音符密度和分布模式

### HealthAdaptive
血量自适应模组
- 支持根据玩家表现动态调整血量系统
- 支持自动平衡难度

### AccuracyAdaptive
准确率自适应模组
- 支持实时监测准确率
- 支持动态调整判定或速度

### DP - DoublePlay
双打模式模组
- 支持分屏或分区显示
- 支持独立的判定和计分系统

### DS - DoubleSpace
双空格模组
- 支持改变音符排列规律
- 支持提供不同的节奏挑战

### Gracer
Grace 判定优化模组
- 支持优化 Grace 判定逻辑
- 支持提升判定准确性

### LNTransformer
长条变换模组
- 支持多种变换模式
- 支持可配置变换参数

### DD - LN Double Distribution
长条双重分布模组
- 支持基于种子的随机分布
- 支持保持谱面整体结构

### LSA - LN Long Short Addition
长条长短添加模组
- 支持智能生成长短长条
- 支持与原谱面节奏协调

### LNS - LN Simplify
长条简化模组
- 支持降低长条复杂度
- 适合初学者练习

### RA - Release Adjust
释放判定调整模组
- 支持调整释放时间窗口
- 支持改善长条尾部判定体验

### RY - Remedy
修复模组
- 支持自动检测并修复问题
- 支持手动配置修复规则

### PT - PlayfieldTransformation
谱面变换模组
- 支持多种变换效果
- 支持可配置变换参数

## 贡献者(krrcream) Mod
以下Mod由[krrcream](https://github.com/krrcream)([osu! Profile](https://osu.ppy.sh/users/14769563))开发，经过了我的算法优化和代码重构。
### KrrRandomPlus: 随机增强模组
- 类BMS系的随机增强
- 支持更智能的谱面改造

