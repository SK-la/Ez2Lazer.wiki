# 脚本皮肤 API 文档（中文）

[中文](./SCRIPTED_SKIN_API-中文) | [English](./SCRIPTED_SKIN_API-English)

本文记录当前实现中可直接使用的接口与核心类。

## 1. 核心概念：直接继承 Skin 类

当前脚本皮肤的推荐做法是**直接继承 `Skin` 类**，而不是实现 `IScriptedSkin` 接口。

### 基本结构

```csharp
public class MyScriptedSkin : Skin
{
    // 必须提供 CreateInfo() 静态方法
    public static SkinInfo CreateInfo() => new SkinInfo
    {
        Name = "MySkin",
        Creator = "Author Name",
        Protected = false,
        InstantiationInfo = typeof(MyScriptedSkin).GetInvariantInstantiationInfo(),
    };

    protected readonly IStorageResourceProvider Resources;

    // 默认构造函数（用于手动创建）
    public MyScriptedSkin(IStorageResourceProvider resources)
        : this(CreateInfo(), resources)
    {
    }

    // 脚本加载器使用的构造函数
    [UsedImplicitly(ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature)]
    public MyScriptedSkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
        : base(skin, resources, fallbackStore)
    {
        Resources = resources;
    }

    // 重写 Skin 的方法
    public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT) 
        => Textures?.Get(componentName, wrapModeS, wrapModeT);

    public override ISample GetSample(ISampleInfo sampleInfo) { /* ... */ }
    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup) { /* ... */ }
    public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup) { /* ... */ }
}
```

### 关键要点

- **不要写 `namespace`**：`.csx` 脚本应使用全局命名空间
- **必须提供 `CreateInfo()`**：返回 `SkinInfo` 对象，包含元数据
- **构造函数签名**：必须有 `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` 构造函数
- **添加 `[UsedImplicitly]` 属性**：防止编译器警告未使用的构造函数

## 2. Skin 基类核心方法

脚本皮肤通过重写 `Skin` 类的方法来提供自定义行为。

### GetTexture

```csharp
public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT)
```

从纹理存储中获取纹理。通常直接委托给基类的 `Textures` 属性。

### GetSample

```csharp
public override ISample GetSample(ISampleInfo sampleInfo)
```

获取音频样本。可以返回自定义样本或虚拟样本。

### GetDrawableComponent

```csharp
public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
```

获取可绘制组件。这是脚本皮肤的核心方法，用于自定义 HUD 元素、游戏界面等。

支持的查找类型：
- `GlobalSkinnableContainerLookup`：全局容器（如 MainHUDComponents）
- `ManiaSkinComponentLookup`：Mania 模式专用组件
- 其他规则集特定的组件查找

### GetConfig

```csharp
public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup)
```

获取配置值。支持：
- `GlobalSkinColours`：全局颜色配置
- `SkinComboColourLookup`：连击颜色
- `ManiaSkinConfigurationLookup`：Mania 模式配置
- 其他皮肤配置项

## 3. Mania Transformer

对于 Mania 模式，可以创建专用的 transformer 来覆盖特定行为。

### 基本结构

```csharp
public class ManiaMySkinTransformer : SkinTransformer
{
    private readonly ManiaBeatmap beatmap;

    public ManiaMySkinTransformer(ISkin skin, IBeatmap beatmap)
        : base(skin)
    {
        this.beatmap = (ManiaBeatmap)beatmap;
    }

    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
    {
        switch (lookup)
        {
            // Mania 玩法内各皮肤部件（列背景、Note、判定线等）
            case ManiaSkinComponentLookup maniaLookup:
                switch (maniaLookup.Component)
                {
                    case ManiaSkinComponents.ColumnBackground:
                        return new ManiaCustomColumnBg(Skin);

                    case ManiaSkinComponents.Note:
                        return new ManiaCustomNote(Skin);
                }
                break;

            // Mania HUD 容器（仅当 Ruleset 为 Mania 时生效）
            case GlobalSkinnableContainerLookup containerLookup
                when containerLookup.Lookup == GlobalSkinnableContainers.MainHUDComponents
                     && containerLookup.Ruleset != null:
                return new DefaultSkinComponentsContainer(_ => { })
                {
                    Children = new Drawable[] { new ManiaHudBadge() },
                };
        }

        return base.GetDrawableComponent(lookup);
    }

    public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup)
    {
        if (lookup is ManiaSkinConfigurationLookup maniaLookup)
        {
            switch (maniaLookup.Lookup)
            {
                case LegacyManiaSkinConfigurationLookups.ColumnWidth:
                    return SkinUtils.As<TValue>(new Bindable<float>(64));
                case LegacyManiaSkinConfigurationLookups.HitPosition:
                    return SkinUtils.As<TValue>(new Bindable<float>(430));
            }
        }
        return base.GetConfig<TLookup, TValue>(lookup);
    }
}
```

### `GetDrawableComponent` 的 `switch` 说明

Transformer 收到的 `lookup` 与主皮肤相同，常见分支如下：

| `lookup` 类型 | 典型用途 |
|---------------|----------|
| `ManiaSkinComponentLookup` | 替换列背景、Note、LN、舞台、判定爆炸等 Mania 部件 |
| `GlobalSkinnableContainerLookup` | 替换/布局 Mania 游玩 HUD（`MainHUDComponents`，且 `Ruleset != null`） |
| `SkinComponentLookup<HitResult>` | 替换判定贴图（高级；多数情况用内置 Ez 组件即可） |

`ManiaSkinComponents` 枚举值：

`ColumnBackground`、`HitTarget`、`KeyArea`、`Note`、`HoldNoteHead`、`HoldNoteTail`、`HoldNoteBody`、`HitExplosion`、`StageBackground`、`StageForeground`、`BarLine`

处理不到的 `lookup` 应 `return base.GetDrawableComponent(lookup)`，回退到主皮肤脚本。

### 返回自定义 `Drawable`

Transformer **只注入** `(ISkin skin, IBeatmap beatmap)`，不注入 `IStorageResourceProvider`。自定义部件通过以下方式拿资源：

#### 方式 A：`[Resolved]`（推荐，Drawable 会进场景树）

自定义类必须是 `Drawable` 子类，并作为 `return` 结果挂入场景（单独 `return` 或放进 `DefaultSkinComponentsContainer.Children`）。`Load()` 时框架注入 `EzResourceStore`：

```csharp
using osu.Framework.Allocation;
using osu.Framework.Graphics;
using osu.Framework.Graphics.Containers;
using osu.Framework.Graphics.Sprites;
using osu.Game.EzOsuGame;

// 列顶装饰：从 EzResources 读图
public partial class ManiaHudBadge : Sprite
{
    [Resolved]
    private EzResourceStore ez { get; set; } = null!;

    [BackgroundDependencyLoader]
    private void load()
    {
        Texture = ez.Get("Modify/Tachie/badge");
        RelativeSizeAxes = Axes.None;
        Size = new Vector2(64);
    }
}
```

注意：`[Resolved]` 在 `Load` 之后才可用，**不要在构造函数里访问**；需显式 `using osu.Framework.Allocation`。

#### 方式 B：构造函数传入 `ISkin`（Transformer 里 `new` 时传入 `Skin`）

适合需要在构造阶段就定好贴图、或不想依赖 `[Resolved]` 的写法：

```csharp
public class ManiaCustomColumnBg : Box
{
    public ManiaCustomColumnBg(ISkin skin)
    {
        RelativeSizeAxes = Axes.Both;
        // 走皮肤查找链：脚本目录 / skin.ini / 主皮肤 GetTexture 重写
        // 也可在 Transformer 的 case 里：return new ManiaCustomColumnBg(Skin);
    }
}

// 走皮肤查找链：脚本目录 / skin.ini / 主皮肤 GetTexture 重写
public class ManiaCustomNote : Sprite
{
    public ManiaCustomNote(ISkin skin)
    {
        Texture = skin.GetTexture("note/custom/mynote");  // 图片放脚本目录，由主皮肤 GetTexture 提供
    }
}
```

`SkinTransformer.Skin` 即底层脚本皮肤（`ScriptedSkinWrapper`），纹理查找会经过主皮肤的 `GetTexture` 实现（通常只覆盖**脚本目录**资源）。

#### 方式 C：读 `EzResources/` 全局包 → 用 `[Resolved]`（不要强转 `resources`）

`EzResourceStore` 不在 Transformer / 主皮肤构造函数的 `resources` 里。需要 `EzResources/note`、`Modify/` 等路径时，应 **`return` 一个带 `[Resolved] EzResourceStore` 的自定义 `Drawable`**（与方式 A 相同），或直接使用内置 `EzHUD*` 组件（它们内部已 Resolved）。

```csharp
// 正确：自定义 Drawable 内 Resolved
return new ManiaEzResourceSprite();

public partial class ManiaEzResourceSprite : Sprite
{
    [Resolved] private EzResourceStore ez { get; set; } = null!;

    [BackgroundDependencyLoader]
    private void load() => Texture = ez.Get("Modify/Tachie/badge");
}
```

```csharp
// 错误：主皮肤 / Transformer 构造函数里永远进不去
if (Resources is EzResourceStore ez) { ... }
```

### 完整示例：替换列背景并挂 HUD 角标

```csharp
public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
{
    switch (lookup)
    {
        case ManiaSkinComponentLookup maniaLookup:
            switch (maniaLookup.Component)
            {
                case ManiaSkinComponents.ColumnBackground:
                    return new ManiaCustomColumnBg(Skin)
                    {
                        Colour = new Color4(0.1f, 0.1f, 0.15f, 1f),
                    };
            }
            break;

        case GlobalSkinnableContainerLookup { Lookup: GlobalSkinnableContainers.MainHUDComponents, Ruleset: not null }:
            return new DefaultSkinComponentsContainer(container =>
            {
                var badge = container.ChildrenOfType<ManiaHudBadge>().FirstOrDefault();
                badge?.MoveTo(new Vector2(10, 10));
            })
            {
                Children = new Drawable[] { new ManiaHudBadge() },
            };
    }

    return base.GetDrawableComponent(lookup);
}
```

### 命名规则

- **推荐**：`Mania<SkinName>SkinTransformer.csx`
- **兼容**：`ManiaTransformer.csx`

### 查找优先级

1. `Mania{MainScriptStem}Transformer.csx`（例如主脚本是 `MySkin.csx`，则找 `ManiaMySkinTransformer.csx`）
2. `ManiaTransformer.csx`

Transformer 会优先处理 `GetConfig` 和 `GetDrawableComponent`，未处理的请求回退到主皮肤。

完整可复制示例（EzResources BPM 帧动画 + 暂停时停/不停两种写法）：[**Mania Transformer 示例文档**](./SCRIPTED_SKIN_EXAMPLE-ManiaTransformer-中文)

## 4. SkinInfo 元数据

通过 `CreateInfo()` 静态方法提供皮肤元数据。

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "MySkin",           // 皮肤显示名称
    Creator = "Author Name",   // 作者名称（可为空）
    Protected = false,         // 是否受保护（true 时编辑会创建副本）
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

### 字段说明

- **Name**：皮肤在列表中的显示名称
- **Creator**：作者名称，为空时在显示名中自动省略
- **Protected**：设为 `true` 时，编辑器修改会先创建副本，不会直接修改原皮肤
- **InstantiationInfo**：类型实例化信息，用于反射创建实例

### 显示名格式

游戏内显示名固定为：`[Script] {Name} {Creator}`

- 仅脚本皮肤使用该模板
- `Creator` 为空时自动 `TrimEnd()`，不会残留尾部空格

---

## 5. 构造函数注入（DI）模型

脚本皮肤**没有**独立的 DI 容器（不像 ASP.NET 那样自动解析任意类）。加载器 `SandboxedScriptRunner` 在编译脚本后，用**构造函数参数匹配**创建实例。

### 主皮肤脚本注入什么

游戏加载主 `.csx` 时调用：

```csharp
LoadScriptAsync<IScriptedSkin>(scriptPath, skinInfo, resources)
```

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `skinInfo` | `SkinInfo` | 皮肤列表元数据 | 含 Name、Creator、Protected 等 |
| `resources` | `IStorageResourceProvider` | **`SkinManager`** | 渲染器、音频、Realm、`files/` 等（**不是** `EzResourceStore`） |
| `fallbackStore`（自动追加） | `IResourceStore<byte[]>` | 脚本目录 `NativeStorage` | 与 `.csx` 同目录的图片、`skin.ini`、布局 JSON |

> **注意**：`resources` 运行时类型是 **`SkinManager`**。主皮肤构造函数里 `if (resources is EzResourceStore ez)` 在正常游玩时**永远为 false**，不可用于加载 `EzResources/`。

加载器会按顺序尝试兼容的构造函数签名：

1. `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` — **推荐，主脚本用这个**
2. `(SkinInfo, IStorageResourceProvider)`
3. `(IStorageResourceProvider)` — 多用于测试/手动 new

`fallbackStore` 由加载器自动注入，对应 `EzResources/ScriptedSkin/<FolderName>/` 目录下的文件。把它传给 `base(skin, resources, fallbackStore)` 后，基类会把它并入 `Skin` 内部的资源链。

### Mania Transformer 注入什么

```csharp
LoadScriptAsync<SkinTransformer>(transformerPath, sourceSkin, beatmap)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `sourceSkin` | `ISkin` | 当前脚本皮肤（`ScriptedSkinWrapper`），可通过 `Skin` 属性继续查纹理/HUD |
| `beatmap` | `IBeatmap` | 当前谱面，Mania 下可强转为 `ManiaBeatmap` |

Transformer **不会**再单独注入 `IStorageResourceProvider`；需要资源时通过 `Skin.GetTexture(...)` 或把主皮肤里保存的 `Resources` 字段自行传下去。

### 自定义辅助类怎么拿依赖

脚本里新建的类（自定义 `Drawable`、工具类等）**不会**被自动注入。常见做法：

1. **构造函数手动传入** `IStorageResourceProvider`（实为 `SkinManager`）、`ISkin` 或你的 `Skin` 子类实例
2. 在 `GetDrawableComponent` 里 `new MySprite(this)` 或 `new MySprite(Resources)`
3. 需要皮肤查找链时用 `ISkin`（含 `GetTexture` / `GetAnimation` 扩展），不要自己拼路径
4. 需要 **`EzResources/` 全局资源包**时：在自定义 **`Drawable` 子类**里用 `[Resolved] EzResourceStore`（见 §8.3），不要指望构造函数里的 `resources` 强转

```csharp
public class MyBadge : Sprite
{
    public MyBadge(ISkin skin)
    {
        Texture = skin.GetTexture("badge");
    }
}

// 在 GetDrawableComponent 中：
return new Container
{
    Children = new Drawable[] { new MyBadge(this), /* ... */ }
};
```

---

## 6. `IStorageResourceProvider`（游戏注入接口）

主皮肤构造函数收到的 `resources` 即此接口。**脚本皮肤加载时实际传入 `SkinManager`**（`SkinManager` 同时实现 `ISkinSource` 与 `IStorageResourceProvider`）。

`EzResourceStore` 是另一个独立实例，通过游戏 DI 缓存供 HUD 等组件 `[Resolved]` 使用，**不会**作为 `resources` 注入主皮肤脚本。

| 成员 | 类型 | 用途（`SkinManager` 实现下） |
|------|------|------------------------------|
| `Renderer` | `IRenderer` | 创建 `TextureStore`、绘制相关对象时必需 |
| `AudioManager` | `AudioManager?` | 样本存储、播放 |
| `Files` | `IResourceStore<byte[]>` | 数据目录下 `files/` 用户文件（**不是** `EzResources/`） |
| `Resources` | `IResourceStore<byte[]>` | 游戏内置 DLL 资源 |
| `RealmAccess` | `RealmAccess` | Realm 数据库访问（高级用途，慎用） |
| `CreateTextureLoaderStore(underlyingStore)` | `IResourceStore<TextureUpload>?` | 把字节流存储包装成可加载纹理的存储 |

脚本中请**保存为字段**（如 `protected readonly IStorageResourceProvider Resources`），用于 `Renderer`、脚本目录 `TextureStore` 等；**读 `EzResources/` 请走 §8.3 的 `[Resolved]` 路径**。

---

## 7. `Skin` 基类可访问成员

继承 `Skin` 后，除重写方法外还可直接使用：

| 成员 | 说明 |
|------|------|
| `Textures` | `TextureStore?`，查找 `skin.ini` + Realm 皮肤文件 + `fallbackStore` 中的纹理 |
| `Samples` | `ISampleStore?`，查找皮肤目录中的 `.wav/.mp3/.ogg` |
| `FallbackStore` | `IResourceStore<byte[]>?`，仅脚本目录（与 `.csx` 同级） |
| `Configuration` | `SkinConfiguration`，`skin.ini` 解析结果（连击色、Mania 列宽等） |
| `SkinInfo` | `Live<SkinInfo>`，当前皮肤元数据 |
| `Name` | 皮肤名称字符串 |
| `LayoutInfos` | HUD 布局 JSON（`MainHUDComponents.json` 等） |

---

## 8. 加载图片与动画：该用哪个 API

按查找范围从窄到宽：

### 8.1 脚本目录内图片（与 `.csx` 同级）

放在 `EzResources/ScriptedSkin/<FolderName>/` 下，例如 `badge.png`、`frames-0.png`。

**方式 A — 走皮肤查找链（推荐）**

重写 `GetTexture` 并委托给基类，自定义 `Drawable` 通过 `ISkin` 查找：

```csharp
public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT)
    => Textures?.Get(componentName, wrapModeS, wrapModeT);

// 自定义类中：
Texture? tex = skin.GetTexture("badge");
```

**方式 B — 直接用 `Textures`**

```csharp
Texture? tex = Textures?.Get("badge");
```

**方式 C — 帧动画（官方扩展）**

对实现了 `ISkin` 的实例（`this` 或 `Skin` 属性）：

```csharp
Drawable? anim = this.GetAnimation("frames", animatable: true, looping: true);
// 会按 frames-0, frames-1, ... 探测（与 legacy skin 规则一致）
```

### 8.2 仅脚本目录、绕过 skin.ini

使用构造函数注入的 `fallbackStore`，或自行创建 `TextureStore`：

```csharp
// fallbackStore 已由 base(...) 挂入 Textures；也可单独使用：
if (FallbackStore != null)
{
    var loader = Resources.CreateTextureLoaderStore(FallbackStore);
    using var localTextures = new TextureStore(Resources.Renderer, loader);
    Texture? tex = localTextures.Get("overlay");
}
```

### 8.3 `EzResources` 全局资源包

`EzResources/`（note、Stage、GameTheme、Modify 等）由 **`EzResourceStore`** 提供 API（`Get`、`GetNote`、`GetAnimation` 等）。

#### 可靠入口：`[Resolved]`（自定义 Drawable）

`EzResourceStore` 注册在游戏 DI 缓存中（`OsuGameBase`），与注入主皮肤脚本的 `SkinManager` **不是同一个对象**。在会挂入场景树的 `Drawable` 里：

```csharp
using osu.Framework.Allocation;
using osu.Game.EzOsuGame;

public partial class MyEzSprite : Sprite
{
    [Resolved]
    private EzResourceStore ez { get; set; } = null!;

    [BackgroundDependencyLoader]
    private void load()
    {
        Texture? note = ez.GetNote("whitenote");
        Texture? stage = ez.GetStage("StageLeft");
        Texture? any   = ez.Get("GameTheme/foo/bar");
        Drawable? anim = ez.GetAnimation("ColumnLight/EzColumnLight");
    }
}
```

也可 `[Resolved] EzLocalTextureFactory`（与 Ez Pro 列/note 联动、随 `Ez2Setting` 刷新）。

#### 不可靠：`if (Resources is EzResourceStore ez)`（主皮肤构造函数）

脚本加载调用 `LoadScriptAsync(..., skinInfo, skinManager)`，`resources` **始终是 `SkinManager`**。仓库里 `EzProSkin.csx` 等示例中的 `if (resources is EzResourceStore)` 在脚本皮肤实际加载路径下**不可达**，仅作历史参考；玩家自制皮肤不应复制此写法。

若不想写 `Drawable`，替代方案：
- 把图片放在**脚本目录**，用 `Textures` / `GetTexture` / `FallbackStore`（§8.1）
- 在 HUD 里放内置 `EzHUDSpritePlus` 等组件，由组件内部 Resolved 读 `EzResources`
- 用 `GlobalConfigStore.EzConfig` 读 **NoteSetName / StageName** 等设置名，贴图仍由 Resolved 的 `Drawable` 加载

### 8.4 在自定义 `Drawable` 里显示图片（完整示例）

```csharp
public class ScriptLocalSprite : Sprite
{
    public ScriptLocalSprite(IStorageResourceProvider resources, IResourceStore<byte[]> scriptStore, string path)
    {
        var loader = resources.CreateTextureLoaderStore(scriptStore);
        using var store = new TextureStore(resources.Renderer, loader);
        Texture = store.Get(path);
    }
}

// 主皮肤构造函数中保存 scriptStore 引用：
private readonly IResourceStore<byte[]>? scriptStore;

public MyScriptedSkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
    : base(skin, resources, fallbackStore)
{
    Resources = resources;
    scriptStore = fallbackStore;
}

// GetDrawableComponent 中：
if (scriptStore != null)
    children.Add(new ScriptLocalSprite(Resources, scriptStore, "my_icon"));
```

路径**不要写扩展名**（与 osu skin 惯例一致）；文件放脚本目录即可。

---

## 9. `EzResourceStore` API 速查

以下 API 属于 `EzResourceStore` 类。在脚本皮肤中应通过 **`[Resolved] EzResourceStore`** 在 `Drawable` 内调用（见 §8.3），**不要**在主皮肤构造函数里对 `resources` 做 `is EzResourceStore` 判断。

| 方法 | 说明 |
|------|------|
| `Get(path)` | EzResources 相对路径加载纹理 |
| `GetNote(component)` | 当前 NoteSet 下的 note 组件 |
| `GetStage(component)` | 当前 Stage 下的舞台组件 |
| `GetTextures(...)` / `GetAnimation(...)` | 按 `-` / `_` 分隔符探测帧动画 |
| `GetAnimationFromTemplate(...)` | 按 `{result}`、`{0}` 模板加载判定动画 |
| `GetSample(name)` | EzResources/Samples 下样本 |
| `BuildNotePath` / `BuildStagePath` | 拼路径字符串 |
| `GetEzResourceStream(path)` | 读非图片资源流（文本、配置等） |

---

## 10. `GlobalConfigStore` 静态全局配置

`GlobalConfigStore`（`osu.Game.EzOsuGame.Configuration`）是 Ez2Lazer 提供的**静态全局配置入口**，在 `OsuGameBase` 启动时写入。脚本皮肤与 Mania Transformer 中**无需 `[Resolved]`**，任意位置可直接访问当前玩家的设置值。

> 类名是 **`GlobalConfigStore`**（不是 GlobalConfig）。`osu.Game.EzOsuGame.Configuration` 已在脚本编译的 global using 中，一般无需额外 `using`。

### 两个配置管理器

| 静态属性 | 类型 | 对应设置 |
|----------|------|----------|
| `GlobalConfigStore.Config` | `OsuConfigManager` | **官方 lazer 设置**（`OsuSetting` 枚举） |
| `GlobalConfigStore.EzConfig` | `Ez2ConfigManager` | **Ez2Lazer 扩展设置**（`Ez2Setting` 枚举） |

游戏启动时赋值（见 `OsuGameBase`）：

```csharp
GlobalConfigStore.Config = LocalConfig;      // 官方 OsuConfigManager
GlobalConfigStore.EzConfig = Ez2ConfigManager;
```

### 读取方式

两者均继承框架 `ConfigManager<T>`，常用 API：

```csharp
// 读取当前快照值
T value = GlobalConfigStore.EzConfig.Get<T>(Ez2Setting.SomeSetting);
T official = GlobalConfigStore.Config.Get<T>(OsuSetting.SomeSetting);

// 订阅变更（布局/皮肤随设置实时更新时使用）
IBindable<T> bindable = GlobalConfigStore.EzConfig.GetBindable<T>(Ez2Setting.SomeSetting);
bindable.BindValueChanged(e => { /* 响应设置变化 */ });
```

### 在 Mania Transformer 中的典型用法

`docs/EzProScriptedSkin/ManiaEzProSkinTransformer.csx` 即在构造时缓存 Ez 皮肤相关 bindable：

```csharp
using osu.Game.EzOsuGame.Configuration;

public class ManiaMySkinTransformer : SkinTransformer
{
    private readonly Ez2ConfigManager ezConfig;
    private readonly IBindable<double> hitPosition;

    public ManiaMySkinTransformer(ISkin skin, IBeatmap beatmap)
        : base(skin)
    {
        ezConfig = GlobalConfigStore.EzConfig;

        hitPosition = ezConfig.GetBindable<double>(Ez2Setting.HitPosition);
        var columnWidth = ezConfig.GetBindable<double>(Ez2Setting.ColumnWidth);
        var specialFactor = ezConfig.GetBindable<double>(Ez2Setting.SpecialFactor);
    }

    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
    {
        // 例如按玩家 HitPosition 摆放 HUD
        // float y = (float)hitPosition.Value;
        return base.GetDrawableComponent(lookup);
    }
}
```

### 常用 `Ez2Setting` 示例（皮肤/玩法相关）

| `Ez2Setting` | 含义 |
|--------------|------|
| `ColumnWidth` / `SpecialFactor` | 列宽与特殊列倍率 |
| `HitPosition` | 判定线位置 |
| `NoteSetName` / `StageName` | 当前 Note / Stage 资源包名 |
| `ManiaHitMode` / `ManiaHealthMode` | Mania 判定模式 / 血量模式 |
| `ColumnTypeOf4K` … `ColumnTypeOf10K` | 各键型列分类 |
| `BeatmapPreviewMode` / `KeySoundPreviewMode` | 选歌预览行为 |

完整列表见源码 `Ez2ConfigManager.cs` 中的 `Ez2Setting` 枚举。

### 常用 `OsuSetting` 示例（官方设置）

| `OsuSetting` | 含义 |
|--------------|------|
| `AudioOffset` | 全局音频偏移 |
| `DimLevel` / `BlurLevel` | 背景暗化 / 模糊 |
| `ShowStoryboard` | 是否显示故事板 |
| `GameplayCursorSize` | 游玩光标大小 |
| `HUDVisibilityMode` | HUD 可见性 |

读取官方设置需 `using osu.Game.Configuration;`（`OsuSetting` 在此命名空间）。

```csharp
using osu.Game.Configuration;

double offset = GlobalConfigStore.Config.Get<double>(OsuSetting.AudioOffset);
bool showSb = GlobalConfigStore.Config.Get<bool>(OsuSetting.ShowStoryboard);
```

### 注意事项

- **生效时机**：正常游玩时 `Config` / `EzConfig` 已由游戏初始化；单元测试等场景可调用 `GlobalConfigStore.EnsureInitialized()` 获取临时 Ez 配置。
- **优先读、慎写入**：脚本皮肤通常只**读取**设置驱动布局与资源路径；随意 `Set` 会改动玩家全局配置。
- **与 `[Resolved]` 的关系**：`GlobalConfigStore` 是静态入口，自定义 `Drawable` 里也可直接用，不必再解析 `Ez2ConfigManager`；需要随设置刷新 UI 时用 `GetBindable` 订阅。
- **与皮肤 `GetConfig` 的区别**：`Skin.GetConfig` 提供的是**皮肤资源/legacy skin.ini** 语义；`GlobalConfigStore` 提供的是**玩家游戏设置**（设置界面里的选项）。

---

## 11. 辅助 API

### `SkinUtils.As<TValue>(bindable)`

在 `GetConfig` 中返回强类型 `Bindable` 时使用：

```csharp
return SkinUtils.As<TValue>(new Bindable<float>(64));
```

### `SkinTransformer.Skin`

Transformer 中访问底层皮肤的 `GetTexture` / `GetDrawableComponent`：

```csharp
Texture? tex = Skin.GetTexture("hit300");
```

### 自动 `global using`

编译脚本时无需手写以下命名空间（见 `ScriptedSkinCompilation`）：

`System`、`System.Linq`、`osu.Framework.Graphics*`、`osu.Framework.IO.Stores`、`osu.Game.Skinning`、`osu.Game.EzOsuGame.HUD`、`osu.Game.Rulesets.Mania*`、`osuTK` 等。

仍需在脚本顶部显式 `using` 未列入列表的类型（如 `osu.Game.EzOsuGame` 用于 `EzResourceStore`）。

---

## 12. 安全与限制

- 脚本在**游戏进程内**编译运行，属于受信任本地代码，不是完全沙箱。
- 源码禁止直接出现 `System.IO`、`System.Net`、`System.Reflection` 等字符串（见 `SandboxedScriptRunner.validateScriptSafety`）；资源访问应通过 `IResourceStore` / `TextureStore` / `EzResourceStore`。
- 脚本目录外的文件：用 `EzResourceStore.Get` / `Files` 访问 `EzResources`；不要尝试 `File.ReadAllText`。
- 详细说明见仓库 [`docs/ScriptedSkin-Security.md`](https://github.com/SK-la/Ez2Lazer/blob/master/docs/ScriptedSkin-Security.md)。

