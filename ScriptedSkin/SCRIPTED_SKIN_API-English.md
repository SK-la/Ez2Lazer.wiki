# Scripted Skin API Documentation -English

This document records the interfaces and core classes available in the current implementation.

## 1. Core Concept: Directly Inherit Skin Class

The recommended approach for scripted skins is to **directly inherit the `Skin` class**, rather than implementing the `IScriptedSkin` interface.

### Basic Structure

```csharp
public class MyScriptedSkin : Skin
{
    // Must provide CreateInfo() static method
    public static SkinInfo CreateInfo() => new SkinInfo
    {
        Name = "MySkin",
        Creator = "Author Name",
        Protected = false,
        InstantiationInfo = typeof(MyScriptedSkin).GetInvariantInstantiationInfo(),
    };

    protected readonly IStorageResourceProvider Resources;

    // Default constructor (for manual creation)
    public MyScriptedSkin(IStorageResourceProvider resources)
        : this(CreateInfo(), resources)
    {
    }

    // Constructor used by script loader
    [UsedImplicitly(ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature)]
    public MyScriptedSkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
        : base(skin, resources, fallbackStore)
    {
        Resources = resources;
    }

    // Override Skin methods
    public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT) 
        => Textures?.Get(componentName, wrapModeS, wrapModeT);

    public override ISample GetSample(ISampleInfo sampleInfo) { /* ... */ }
    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup) { /* ... */ }
    public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup) { /* ... */ }
}
```

### Key Points

- **Do not write `namespace`**: `.csx` scripts should use global namespace
- **Must provide `CreateInfo()`**: Returns a `SkinInfo` object containing metadata
- **Constructor signature**: Must have `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` constructor
- **Add `[UsedImplicitly]` attribute**: Prevents compiler warnings about unused constructors

## 2. Skin Base Class Core Methods

Scripted skins provide custom behavior by overriding methods of the `Skin` class.

### GetTexture

```csharp
public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT)
```

Retrieves textures from texture storage. Typically delegates directly to the base class's `Textures` property.

### GetSample

```csharp
public override ISample GetSample(ISampleInfo sampleInfo)
```

Retrieves audio samples. Can return custom samples or virtual samples.

### GetDrawableComponent

```csharp
public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
```

Retrieves drawable components. This is the core method for scripted skins, used to customize HUD elements, game interface, etc.

Supported lookup types:
- `GlobalSkinnableContainerLookup`: Global containers (e.g., MainHUDComponents)
- `ManiaSkinComponentLookup`: Mania mode specific components
- Other ruleset-specific component lookups

### GetConfig

```csharp
public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup)
```

Retrieves configuration values. Supports:
- `GlobalSkinColours`: Global color configuration
- `SkinComboColourLookup`: Combo colors
- `ManiaSkinConfigurationLookup`: Mania mode configuration
- Other skin configuration items

## 3. Mania Transformer

For Mania mode, you can create dedicated transformers to override specific behaviors.

### Basic Structure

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
        // Customize Mania components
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

### Naming Conventions

- **Recommended**: `Mania<SkinName>SkinTransformer.csx`
- **Compatible**: `ManiaTransformer.csx`

### Lookup Priority

1. `Mania{MainScriptStem}Transformer.csx` (e.g., if main script is `MySkin.csx`, looks for `ManiaMySkinTransformer.csx`)
2. `ManiaTransformer.csx`

The transformer prioritizes handling `GetConfig` and `GetDrawableComponent`, with unhandled requests falling back to the main skin.

## 4. SkinInfo Metadata

Provide skin metadata through the `CreateInfo()` static method.

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "MySkin",           // Skin display name
    Creator = "Author Name",   // Author name (can be empty)
    Protected = false,         // Whether protected (editing creates a copy when true)
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

### Field Descriptions

- **Name**: Display name of the skin in the list
- **Creator**: Author name, automatically omitted from display name when empty
- **Protected**: When set to `true`, editor modifications first create a copy without directly modifying the original skin
- **InstantiationInfo**: Type instantiation information used for reflection-based instance creation

### Display Name Format

In-game display name format: `[Script] {Name} {Creator}`

- Only scripted skins use this template
- `Creator` is automatically `TrimEnd()` when empty, leaving no trailing spaces

