# Skin 系统（中文）

[中文](./Skin-系统-中文) | [English](./Skin-System-English)

## 这是什么
Ez2Lazer 提供独立于原版的皮肤体系，重点覆盖 Mania 场景表现与高定制 HUD 资源。

- 更多功能在游戏中浏览，这些功能随时会改进，当前页面中只是描述一部分特色功能。

## 全新内置皮肤

- 内置EzPro Skin：最丰富的皮肤基底，拥有高定制能力，并在丰富拓展功能的同时保持性能。
- 内置SBI Skin：(纯代码图形)力量债券皮肤，适合顶级简约玩家的纯色皮肤，一切追求极简、高性能，只保留最基础的圆角调节、note尺寸调节能力。
- 内置Ez2 Skin：(纯代码图形)最初的Ez2Lazer内置皮肤，。
- 三套内置皮肤具备独有的事件订阅机制，能够有效降低在高KPS场景下的性能压力(如10k 全Key音，Full LN 谱面，峰值80KPS时，掉帧情况最高减轻50%以上)。

## 皮肤编辑器

### 改进
- 进入皮肤编辑器时，场景会保持原始显示比例缩放，更好的进行布局整理。
- 从主菜单进入官方皮肤编辑器时，按当前激活的规则集选预览谱，避免 intro 把规则集改成 osu!。
- HUD 通用设置有坐标滑条和等比缩放滑条（约 0.01–10）。
- 皮肤读取加入反序列化保护，减小换版后读取失败提示。

### Ez Pro Skin Tab (左侧新增)
- 左侧按组件类型点选，写回当前皮肤配置。类型为：Note、Stage、Panel、EarlyLate、judgement、combo、ColumnLight。
- EarlyLate、judgement、combo 点选时写入对应 HUD 组件的主题，不改全局 GameTheme。全局主题仍是「套用到全部」的入口。

### Ez Skin Settings Tab (右侧新增)
- 自定义动态下拉栏: 可根据资源包内容动态刷新下拉栏选项。
- 专用/全局的判定线位置、轨道列宽度、特殊列宽度倍率等。
- 投皮：先开伪面尾，再选投皮距离档位（UI 0–8，按 `档位/32 × BPM` 换算）。0 为关闭。进局时锁定；动态投皮关闭时整局用主 BPM 拍长，开启后跟当前拍长。

### Ez Skin Custom Tab (右侧新增)
- 提供更好的自定义皮肤颜色机制，与列类型搭配使用。
- 列类型：根据不同的 KeyMode, 配置每一列的分类，如 S 类会被当做特殊列，受到特殊列宽度倍率的影响。
- 背景颜色的虚化和暗化，提供更好的背景适配能力。
- 面板改斜轨，提供斜轨效果(从使用效果上来说，并不乐观，未来需要详细调试)。

## [EzResources 库]() —自定义功能
> 皮肤资源包路径，在数据文件夹下的 `EzResources` 文件夹内。
> 如果你没找到 `EzResources` 文件夹，阅读[安装指南（中文）](./安装指南-(中文))

### Ez Pro Skin 的自定义功能

- 支持自定义 note、判定图片、stage 面板、Panel 背景、轨道按键光（即按即亮）。
- `EzResources/note` 自定义 note。最低限度需要一张白色 note，如 `EzResources/note/air/whitenote/000.png`。EzPro 会据此生成 Long Note，再配合列颜色使用。
- `EzResources/Stage/{舞台名}/` 整套前景。`Stage/` 下的文件夹可以改名；子文件夹和文件名必须与内置套装一致。选项在打开设置时重新读取。
- `EzResources/Panel/{名字}.png` 整段舞台背景，只认 png。选中后按列总宽等比缩放，底边对齐判定线，画在列虚化下面。列虚化大于 0 时，谱面背景和这张图一起虚化；为 0 时按原图画。颜色设置含透明度，先乘到图上再进入虚化，默认不透明白。选「无」则不画。
- `EzResources/ColumnLight/{套装名}/` 按键光。旧路径 `Column/` 不再使用。只在选中的子文件夹里查找：先按列类型，没有再按 S、E、P、B、A、`ColumnLight`。这一串都没有就不显示。内置图只在 `EzColumnLight` 仍找不到时使用。
- `EzResources/GameTheme/{主题}/` 判定图、连击、Early/Late 等。判定帧模板见 [HUD 组件](./HUD-组件-中文)。
- 列宽、特殊列倍率会作用到面板列宽，以及按键计数、判定时间柱。
- 基于 Ez Pro 的自定义皮肤功能，见 [视频简介](https://www.bilibili.com/video/BV14GDXBXEcg/?spm_id_from=333.1387.homepage.video_card.click)

### Stage `layout.json`

每个舞台套装在 `EzResources/Stage/{舞台名}/Stage/layout.json`。没有这份文件，或缺少 `meter`，整块舞台板不画。

坐标是源图像素、Y 朝上。画到游戏里时 X、Y 都取反。

| 字段 | 作用 |
| --- | --- |
| `body` / `back` / `grooveLight` / `overObject` / `character` | 固定槽位。`path` 相对 `Stage/{舞台名}/Stage`；不写则用该槽位原来的文件名。 |
| `meter` | 血条。含 `gauge`、`bright`、`mask`，与 body 同一套相对坐标。 |
| `parts` | 固定槽位之外的图，必须写 `path`，不按皮肤名分支。 |
| `score` / `combo` | 舞台上的分数和最大连击（不是 HUD 当前连击）。各自有 `enabled`。 |

`score` / `combo` 的 `path` 相对 `Stage/{舞台名}`。共用一套字形时写 `number`；分开时写 `number/score` 与 `number/combo`。字形按 body 名查找。个位锚点与 body 同一坐标系，高一位在 `x + spacing`。

键数文件夹：先用与当前键数同名的目录。没有则先在同奇偶里找（先往下、不低于 4K，再往上），同奇偶耗尽后再找异奇偶。因此 7K 会先落到 5K，而不是 6K。

单帧的 GrooveLight 和血条光按透明度呼吸；多帧仍播序列。

### HUD组件的自定义功能

- 如 `EzHUDSpritePlus` 自定义精灵图，允许自定义动态帧的文件名模版，关联BPM同步动画速度等。
- 这里仅举例，更多组件请在游戏内查看 EzHUD 开头的组件，未来会逐步增加更多可自定义的组件。

### C# 脚本皮肤的自定义功能
> README 文档：[脚本皮肤文档入口](./SCRIPTED_SKIN_README-中文)
>
> 系统说明与命名/加载规则（必读）：[**脚本皮肤说明文档**](./SCRIPTED_SKIN_OVERVIEW-中文)
>
> 接口与关键类 API 参考：[**脚本皮肤 API 文档**](./SCRIPTED_SKIN_API-中文)
>
> 从零开始的使用步骤和常见问题：[**脚本皮肤使用文档**](./SCRIPTED_SKIN_USAGE-中文)

## 使用入口
- `设置 -> 皮肤` 与 `皮肤编辑器`
- `EzResources` 路径下资源目录（按组件约定命名）

## 注意事项
- 部分功能是特定皮肤专用的，请留意设置项的前缀，或鼠标悬浮查看组件的提示信息，以获取更多信息。
- 旧版导入皮肤的拓展能力是不如Ez Pro的，可以考虑使用Ez Pro修改一份自己用的。
- 基于Ez Pro的自定义皮肤功能，随时可能修改、增强，以实际内容为准。
- 如果刚进入游戏就看到 读取皮肤配置失败 提示，说明本地皮肤配置已过时，可以忽略，直接进入皮肤编辑器预览并保存一次即可(一般有效)。
