# Skin 系统（中文）

[中文](./Skin-系统-中文) | [English](./Skin-System-English)

Ez2Lazer 的皮肤系统支持自定义 Mania 舞台和 HUD 资源。

## 内置皮肤

- 内置EzPro Skin：最丰富的皮肤基底，拥有高定制能力，并在丰富拓展功能的同时保持性能。
- 内置SBI Skin：(纯代码图形)力量债券皮肤，适合顶级简约玩家的纯色皮肤，一切追求极简、高性能，只保留最基础的圆角调节、note尺寸调节能力。
- 内置Ez2 Skin：(纯代码图形)最初的Ez2Lazer内置皮肤，。
- 三套内置皮肤具备独有的事件订阅机制，能够有效降低在高KPS场景下的性能压力(如10k 全Key音，Full LN 谱面，峰值80KPS时，掉帧情况最高减轻50%以上)。

## 传统与外置皮肤

- 传统皮肤文件夹导入会去重归档，并持久化文件夹元数据。对外置皮肤目录的编辑可保存并写回。
- 外置皮肤按文件夹保存实例化信息，避免同一类型的皮肤目录互相覆盖；Retro 外置皮肤也支持加载与写回，并兼容遗留类型。

## 皮肤编辑器

完整的 **Ez 皮肤编辑器**（场景库、HUD 蓝图、谱面预览图层、着色预览等）见 **[Ez 皮肤编辑器](./Ez-皮肤编辑器-中文)**。本小节保留 Ez Pro / SBI 内建皮肤在官方编辑器里的参数 Tab 说明。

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

## EzResources 资源库

> 皮肤资源包路径，在数据文件夹下的 `EzResources` 文件夹内。
> 如果你没找到 `EzResources` 文件夹，阅读[安装指南（中文）](./安装指南-(中文))

### Ez Pro Skin 的自定义功能

- 支持自定义 note、判定图片、stage 面板、Panel 背景、轨道按键光（即按即亮）。
- `EzResources/note` 自定义 note。最低限度需要一张白色 note，如 `EzResources/note/air/whitenote/000.png`。EzPro 会据此生成 Long Note，再配合列颜色使用。
- `EzResources/Stage/{舞台名}/` 整套前景。`Stage/` 下的文件夹可以改名；子文件夹和文件名必须与内置套装一致。选项在打开设置时重新读取。
- `EzResources/Panel/{名字}.png` 整段舞台背景，只认 png。选中后按列总宽等比缩放，底边对齐判定线，画在列虚化下面。列虚化大于 0 时，谱面背景和这张图一起虚化；为 0 时按原图画。颜色设置含透明度，先乘到图上再进入虚化，默认不透明白。选「无」则不画。
- `EzResources/ColumnLight/{套装名}/` 按键光。旧路径 `Column/` 不再使用。只在选中的子文件夹里查找：先按列类型，没有再按 S、E、P、B、A、`ColumnLight`。这一串都没有就不显示。内置图只在 `EzColumnLight` 仍找不到时使用。
- `EzResources/GameTheme/{主题}/` 判定图、连击、Early/Late 等。主题名必须是内置枚举，不能靠新建文件夹增加一项。帧探测见下文。
- `EzResources/JudgementLine/JudgementLine_{名字}.png` 舞台判定线贴图，平铺放置，与 `Panel` 同一种写法。舞台目录里自带判定线时优先用舞台那张；都不选就不画。选项在打开设置时重新读取。

### 帧探测

没写帧模板时，按下面顺序找，命中即停。note、舞台序列、按键光、判定、连击和全连都走这一套。

1. 子目录裸帧：`{名字}/000`（三位），没有再试 `{名字}/0`（一位）。
2. 这个子目录里的连字符帧：先 `{名字}-`，再 `{名字}_`，位数同样先三位再一位。
3. 同层连字符帧：父目录里的 `{名字}-`、`{名字}_`，位数顺序相同。
4. 单图：按资源名取一张。同名多后缀时 png 优先于 jpg、jpeg、gif。gif 会保留后缀，因为加载链默认不探 gif。

帧号只认 `{0}` 和 `{000}`。`{00}` 不是帧号。连接符只认 `-` 和 `_`。

写了帧模板时不走上面四层，只查这一条。失败后再按资源名取一张单图。模板里占位符前的 `/` 表示子目录，例如 `{result}/{000}` 只查 `名字/000` 起的一组。

判定图在此之前还有一层名字：先用当前 HitMode 的资源名走上述探测，没有再用回退名走一次。

### 能自己加减的列表

打开对应设置时重新读磁盘。游戏运行中新建的文件夹，要重新打开该设置才出现。

| 列表 | 路径 | 能否自己加减 |
| --- | --- | --- |
| Note Set | `EzResources/note/` 下一层文件夹 | 能。文件夹名就是选项。 |
| Stage Set | `EzResources/Stage/` 下一层文件夹 | 能改名、增减。套装内部的子文件夹和文件名必须与内置套装一致。 |
| Panel | `EzResources/Panel/*.png` | 能。只列出 png，文件名（不含后缀）就是选项。 |
| Judgement Line | `EzResources/JudgementLine/JudgementLine_*.png` | 能。只列出 png，去掉 `JudgementLine_` 前缀后的名字就是选项。选「不覆盖」则只用各 stage layout 里的判定线。 |
| Column Set | `EzResources/ColumnLight/` 下一层文件夹 | 能。 |
| Modify 路径 | `EzResources/Modify/` 下全部子目录 | 能。`EzHUDSpritePlus` 打开设置时读取。 |
| Modify 精灵名 | 当前 Modify 目录里的图片 | 能。改路径或帧模板时重读。 |

不能靠加文件夹变长的列表：

- **GameTheme / 判定、连击、EarlyLate 字体**：下拉是内置枚举。`EzResources/GameTheme/` 里新建一个程序不认识的文件夹，不会成为新主题。左侧预览只显示枚举里、并且磁盘上已有的那些名字。
- 列宽、特殊列倍率会作用到面板列宽，以及按键计数、判定时间柱。
- 基于 Ez Pro 的自定义皮肤功能，见 [视频简介](https://www.bilibili.com/video/BV14GDXBXEcg/?spm_id_from=333.1387.homepage.video_card.click)

### Stage `layout.json`

每个舞台套装在 `EzResources/Stage/{舞台名}/Stage/layout.json`。没有这份文件，或缺少 `meter`，整块舞台板不画。

坐标是源图像素、Y 朝上。画到游戏里时 X、Y 都取反。

#### 通用属性

下面这些字段所有部件都认，写了就用，没写按默认值忽略：

| 字段 | 作用 |
| --- | --- |
| `path` | 该部件的图或图集前缀，相对 `Stage/{舞台名}/Stage`（`score` / `combo` 相对 `Stage/{舞台名}`）。不写则用该槽位原来的文件名。 |
| `x` / `y` | 位置。 |
| `rotation` | 静态旋转，单位为度，**屏幕上顺时针为正**。Unity 场景里是逆时针，导出时已取反。 |
| `pivotX` / `pivotY` | 旋转支点，与 `x` / `y` 同一坐标系。不写就绕自身位置转。 |
| `order` | 图层顺序，越大越靠前，取自 Unity 的 `SortingOrder`。不写用该槽位的默认值。 |

#### 槽位

| 字段 | 作用 |
| --- | --- |
| `body` / `back` / `grooveLight` / `overObject` / `character` | 固定槽位。 |
| `meter` | 血条。含 `gauge`、`bright`、`mask`，与 body 同一套相对坐标。 |
| `judgementLine` | 判定线贴图，见下。 |
| `parts` | 固定槽位之外的图，必须写 `path`，不按皮肤名分支。 |
| `score` / `combo` | 舞台上的分数和最大连击（不是 HUD 当前连击）。各自有 `enabled`。 |
| `keys` | 按键贴图，见下。 |

#### 舞台级设置

| 字段 | 作用 |
| --- | --- |
| `designWidth` | 舞台贴图的设计宽度，默认 412。列宽换算成舞台缩放时以它为准，自制舞台可用别的宽度。 |
| `keyPressFps` | 按键动画帧率（FPS），keybase 与 keypress 共用。默认 3.75，与旧固定帧长等价。 |
| `keysColumnWidth` | 按键数声明是否按列宽缩放按键图，如 `{ "7": true, "9": true, "10": true }`。开启的键数用游戏内实际列宽作为按键图宽度，高度保持源图；未声明的键数保持源图像素尺寸。 |

#### 判定线

```json
"judgementLine": { "path": "JudgementLine", "x": 0, "ratio": 0.2278 }
```

`ratio` 是判定线在 **body 图**里的归一化高度，从底边往上量，0 是底边、1 是顶边。它同时是整块舞台板的缩放锚点：舞台按判定线摆放后，改列宽、改画面缩放都不会让贴图和判定线分离。默认 `246 / 1080`。

贴图取用顺序：舞台目录里 `path` 指定的那张 → `EzResources/JudgementLine/` 里当前选中的那张 → 都不画。判定线是唯一不写 `y` 的部件，纵向位置由 `ratio` 算出。

#### 按键 `keys`

```json
"keys": {
  "5": [
    { "path": "1KeyBase", "x": -164.6, "y": -336.5 },
    { "path": "2KeyBase", "x": -82.3,   "y": -336.5 }
  ]
}
```

- 键是键数（`"4"`、`"5"`…），值是该键数的每列槽位，数组顺序即列顺序。
- `path` 是**底图前缀**，不写帧序号：同一列的 `{前缀}_0`、`{前缀}_1`… 会按前缀自动收集成动画帧，增删帧或改帧序号位数都不用改 layout。
- 按下图不单独记录，由底图前缀把 `Base` 换成 `Press` 推导。命名不是这个规则的舞台就不显示按下层。
- 键图目录名与 body 相同（`_8key`、`_8tkey`…），文件放在其下的 `keybase` / `keypress`。本键数目录找不到时会去其它 `*key` 目录找，供 7/9/10 键复用 5 套图。

键数文件夹：先用与当前键数同名的目录。没有则先在同奇偶里找（先往下、不低于 4K，再往上），同奇偶耗尽后再找异奇偶。因此 7K 会先落到 5K，而不是 6K。

借用的键图按源键数的列间距做成，直接画会互相叠压：在 `keysColumnWidth` 里给该键数写 `true`，按键图宽度改由游戏内实际列宽决定，高度仍取源图。整幅画布型舞台（各列 `x` 相同）不要开启。

#### 分数 / 连击

`score` / `combo` 的 `path` 相对 `Stage/{舞台名}`。共用一套字形时写 `number`；分开时写 `number/score` 与 `number/combo`。取不到时按 `number/score`（连击用 `number/combo`）、`number` 逐级回退。个位锚点与 body 同一坐标系，高一位在 `x + spacing`。

数字组要倾斜时用 `rotation` 加 `pivotX` / `pivotY`。支点应是数字组根节点，不是个位数字：只在个位上转会让整组平移到别处。

#### 图层顺序

各舞台的 Unity `SortingOrder` 并不统一（`GrooveLight` 在 10~15 之间都有），所以绘制顺序来自 `order`，不是固定写死。所有部件先收集再按 `order` 稳定排序，同层保持默认先后。默认值：`back` 2、`body` 10、`keys` 11、`grooveLight` 12、`meter` 12、`overObject` 12、`character` 13、`score` / `combo` 14、`judgementLine` 14。

单帧的 GrooveLight 和血条光按透明度呼吸；多帧仍播序列。

### HUD 组件自定义

- 如 `EzHUDSpritePlus` 自定义精灵图，允许自定义动态帧的文件名模版，关联BPM同步动画速度等。
- 这里仅举例，更多组件请在游戏内查看 EzHUD 开头的组件，未来会逐步增加更多可自定义的组件。

### C# 脚本皮肤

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
