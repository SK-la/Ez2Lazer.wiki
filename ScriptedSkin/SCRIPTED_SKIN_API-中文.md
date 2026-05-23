# 脚本皮肤 API 文档 -中文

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
        // 自定义 Mania 组件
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

### 命名规则

- **推荐**：`Mania<SkinName>SkinTransformer.csx`
- **兼容**：`ManiaTransformer.csx`

### 查找优先级

1. `Mania{MainScriptStem}Transformer.csx`（例如主脚本是 `MySkin.csx`，则找 `ManiaMySkinTransformer.csx`）
2. `ManiaTransformer.csx`

Transformer 会优先处理 `GetConfig` 和 `GetDrawableComponent`，未处理的请求回退到主皮肤。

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

