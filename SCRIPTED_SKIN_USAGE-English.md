# Scripted Skin Usage Guide -English

This page describes the actual usage process for the current version, based on the latest implementation (directly inheriting the `Skin` class).

## 1. Quick Start

### Step 1: Create Directory

Create in game root directory:

```
EzResources/
└── ScriptedSkin/
    └── MySkin/          # Your skin name
```

### Step 2: Create Main Script File

Create `MySkin.csx` in `MySkin/` directory:

```csharp
using JetBrains.Annotations;
using osu.Framework.Audio.Sample;
using osu.Framework.Bindables;
using osu.Framework.Graphics;
using osu.Framework.Graphics.Textures;
using osu.Game.Audio;
using osu.Game.Extensions;
using osu.Game.IO;
using osuTK;
using osuTK.Graphics;

public class MySkin : Skin
{
    public static SkinInfo CreateInfo() => new SkinInfo
    {
        Name = "MySkin",
        Creator = "Your Name",
        Protected = false,
        InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
    };

    protected readonly IStorageResourceProvider Resources;

    public MySkin(IStorageResourceProvider resources)
        : this(CreateInfo(), resources)
    {
    }

    [UsedImplicitly(ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature)]
    public MySkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
        : base(skin, resources, fallbackStore)
    {
        Resources = resources;
    }

    public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT) 
        => Textures?.Get(componentName, wrapModeS, wrapModeT);

    public override ISample GetSample(ISampleInfo sampleInfo)
    {
        // Return custom or virtual samples
        string lookup = sampleInfo.LookupNames.FirstOrDefault() ?? "virtual";
        return new SampleVirtual(lookup);
    }

    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
    {
        // Customize HUD elements here
        return base.GetDrawableComponent(lookup);
    }

    public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup)
    {
        // Customize configuration here
        return base.GetConfig<TLookup, TValue>(lookup);
    }
}
```

**Note:**
- Do not write `namespace`
- Must provide `CreateInfo()` static method
- Must have constructor with `[UsedImplicitly]` attribute

### Step 3: (Optional) Add skin.ini

Create `skin.ini` in `MySkin/` directory:

```ini
[General]
Name: MySkin
Author: Your Name
Version: latest

[Colours]
Combo1: 255,192,0
Combo2: 0,202,0
Combo3: 18,124,255
Combo4: 242,24,57
```

### Step 4: Launch and Select Skin

1. Launch game
2. Open skin selection menu
3. Find and select `[Script] MySkin Your Name`
4. Enter gameplay to see effects

## 2. Resource File Management

Script directory is the skin root directory, resource files can be placed like traditional skins:

### skin.ini

Automatically parsed as `Configuration` by `Skin` base class, supports:
- `[General]`: Basic info (Name, Author, Version)
- `[Colours]`: Color configuration (Combo1-4, MenuGlow, etc.)
- `[Fonts]`: Font configuration
- Other standard skin configuration items

### JSON Layout Files

- `{GlobalSkinnableContainers}.json`: e.g., `MainHUDComponents.json`
- Defines default layout and positions of HUD elements
- Format consistent with traditional skins

### Asset Files

- Textures: `.png`, `.jpg`, etc.
- Sound effects: `.wav`, `.mp3`, etc.
- Fonts: `.ttf`, `.otf`, etc.

Reference in scripts via `Textures?.Get("filename")` and similar methods.

### Constructor Injection

Main script constructor automatically receives fallback store from script directory:

```csharp
public MySkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
    : base(skin, resources, fallbackStore)
{
}
```

No need to manually handle resource loading paths.

## 3. File Naming Recommendations

### Main Script

- **Recommended**: `<SkinName>.csx` (e.g., `MySkin.csx`)
- **Legacy compatible**: `Skin.csx`
- Other `.csx` files (excluding `*Transformer.csx`) are also recognized

### Mania Transformer

- **Recommended**: `Mania<SkinName>Transformer.csx` (e.g., `ManiaMySkinTransformer.csx`)
- **Legacy compatible**: `ManiaTransformer.csx`

### Lookup Priority

System searches for main script in following order:
1. `<DirectoryName>.csx` (exact match with directory name)
2. `*Skin.csx` (first one sorted by filename)
3. `Skin.csx`
4. Other `.csx` files (excluding `*Transformer.csx`)

## 4. Converting Existing C# Skins to Scripts

If you already have a skin project with `.cs` files, you can quickly convert to scripted skin.

### Conversion Steps

1. **Copy class code to `.csx`**
   ```
   Ez2Skin.cs -> MySkin.csx
   ManiaEz2SkinTransformer.cs -> ManiaMySkinTransformer.csx
   ```

2. **Remove `namespace` declaration**
   - Scripts should use global namespace
   - Delete `namespace MyNamespace { ... }` wrapper

3. **Add `CreateInfo()` static method**
   ```csharp
   public static SkinInfo CreateInfo() => new SkinInfo
   {
       Name = "MySkin",
       Creator = "Your Name",
       Protected = false,
       InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
   };
   ```

4. **Ensure correct constructor signature**
   ```csharp
   [UsedImplicitly(ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature)]
   public MySkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
       : base(skin, resources, fallbackStore)
   {
   }
   ```

5. **Add necessary using references**
   - Supplement missing namespaces based on compilation errors
   - Common: `JetBrains.Annotations`, `osu.Game.Extensions`, etc.

6. **Test and verify**
   - Launch game
   - Select scripted skin
   - Check display and behavior

## 5. Display Name and Author Information

Scripted skin display template is fixed:

```
[Script] {Name} {Creator}
```

### Description

- `Name` and `Creator` come from `SkinInfo` returned by script's `CreateInfo()`
- No trailing space when `Creator` is empty
- Examples:
  - `Name = "MySkin"`, `Creator = "Author"` → `[Script] MySkin Author`
  - `Name = "MySkin"`, `Creator = ""` → `[Script] MySkin`

### Modifying Display Name

Modify in `CreateInfo()`:

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "New Name",           // Modify here
    Creator = "New Author",      // Modify here
    Protected = false,
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

Save file after modification, wait for hot reload to take effect.

## 6. Protected Mode

When script metadata has `Protected = true`:

- Editor modifications first create a copy
- Does not directly modify original scripted skin file
- Consistent with built-in protected skin editing strategy

### Enable Protected Mode

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "MySkin",
    Creator = "Author",
    Protected = true,  // Set to true to enable protection
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

### Use Cases

- Distributing unmodifiable skin templates
- Protecting original skins from arbitrary modifications
- Providing stable base skins for other skins to inherit

## 7. Hot Reload Development Workflow

### Automatic Reload

- Automatically reloads after modifying and saving `.csx` files
- Monitored directory is `EzResources/ScriptedSkin/`
- Debounce delay approximately 500ms (avoids multiple reloads from frequent saves)

### Development Process

1. Open `.csx` file for editing
2. Save file (Ctrl+S)
3. Wait approximately 0.5 seconds
4. See update effects immediately in-game
5. If errors occur, check runtime log, fix, and resave

### Manual Reload

Can trigger manual reload via code:

```csharp
await SkinManager.TriggerScriptReload(scriptPath);
```

### Debugging Tips

- Keep game window and code editor side by side
- Save immediately after modifications for rapid iteration
- Check logs to locate problems when encountering errors
- Can use `Logger.Log()` to output debug information

## 8. Common Troubleshooting

### Cannot See Skin

Checklist:

1. **Is path correct?**
   - Must be in `EzResources/ScriptedSkin/<Directory>/`
   - Directory name can be anything, but must have corresponding `.csx` file

2. **Is there a recognizable main script?**
   - Check if filename follows naming conventions
   - Ensure it doesn't end with `*Transformer.csx`

3. **Can script compile?**
   - Check compilation errors in runtime log
   - Common errors: syntax errors, missing using statements, non-existent types

4. **Does CreateInfo() exist?**
   - Must provide public static `CreateInfo()` method
   - Returns valid `SkinInfo` object

### Mania Extension Not Working

Check filenames:

1. `Mania{MainScriptStem}Transformer.csx` (e.g., if main script is `MySkin.csx`, looks for `ManiaMySkinTransformer.csx`)
2. Or `ManiaTransformer.csx`

Ensure:
- Transformer class inherits from `SkinTransformer`
- Constructor signature is `(ISkin skin, IBeatmap beatmap)`
- Overridden necessary methods (`GetDrawableComponent`, `GetConfig`)

### Falls Back to Default Skin After Selection

Usually script loading exception:

- **Syntax errors**: Check braces, semicolons, etc.
- **Constructor signature mismatch**: Must have `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` constructor
- **References sandbox-restricted APIs**: Avoid using filesystem, network, and other dangerous APIs
- **Missing using references**: Supplement namespaces based on compilation errors
- **Type name conflicts**: Ensure class names are unique, don't conflict with system types

### Hot Reload Not Working

1. Confirm file is actually saved under `EzResources/ScriptedSkin/`
2. Check if file extension is `.csx`
3. Check logs for reload-related messages
4. Try restarting game to rescan

### Resource Files Not Found

1. Confirm resource files are in same directory as `.csx`
2. Check filename spelling (case-sensitive)
3. Ensure `skin.ini` format is correct
4. Use `Textures?.Get("filename")` in scripts rather than hardcoded paths

## 9. Recommended Practices

### Code Organization

- **Provide complete CreateInfo()**: Include Name, Creator, Protected, InstantiationInfo
- **Use stable values for Name**: Avoid frequent renaming affecting recognition and save associations
- **Fill real author mark for Creator**: Facilitates list identification and copyright tracking
- **Run main script first, then add Mania transformer**: Develop incrementally, avoid debugging multiple files simultaneously

### Development Habits

- **Small iterations**: Modify one small feature at a time, save and test before continuing
- **Use logs wisely**: Use `Logger.Log()` to output key states and debug information
- **Backup important versions**: Hot reload directly overwrites, recommend using Git or manual backups
- **Comment key logic**: Add comments in `.csx` files to explain design intent

### Performance Considerations

- **Avoid creating大量 objects in GetDrawableComponent**: May cause per-frame allocations
- **Cache frequently used resources**: Load and reuse in constructor
- **Use virtual samples reasonably**: Use `SampleVirtual` when real sound effects aren't needed

### Compatibility

- **Test different resolutions**: Ensure HUD elements display correctly at various screen sizes
- **Consider different rulesets**: Osu, Taiko, Catch, Mania may require different handling
- **Respect user settings**: Don't forcibly override user-preferred settings

## 10. References

- Main entry: `docs/SCRIPTED_SKIN_README.md`
- Overview document: `docs/SCRIPTED_SKIN_OVERVIEW.md`
- API documentation: `docs/SCRIPTED_SKIN_API.md`
- Examples: `docs/TestScriptedSkin/`
