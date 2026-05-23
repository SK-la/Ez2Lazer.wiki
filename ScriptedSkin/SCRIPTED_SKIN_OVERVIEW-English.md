# Scripted Skin Overview Documentation -English

This document describes the actual behavior of the scripted skin feature in the current branch (code is authoritative).

## 1. Objective

Scripted skins allow customization of game skins through `.csx` C# script files, placed in the `EzResources/ScriptedSkin/` directory, automatically discovered and loaded in-game. The same directory can simultaneously contain traditional skin files such as `skin.ini`, layer `*.json` files, and asset files.

**Core Features:**
- Directly inherit the `Skin` class, no need to implement special interfaces
- Supports hot reload, changes take effect automatically after script modification
- Can be mixed with traditional skin resources (textures, sound effects, configuration files)
- Supports Mania mode dedicated transformers

## 2. Directory Structure and Naming Conventions

### Recommended Structure

```
EzResources/
└── ScriptedSkin/
    └── MySkin/
        ├── MySkin.csx                          # Main script (recommended naming: <SkinName>.csx)
        ├── ManiaMySkinTransformer.csx          # Mania extension (optional, recommended: Mania<SkinName>Transformer.csx)
        ├── skin.ini                            # Skin configuration (optional)
        └── MainHUDComponents.json              # HUD layout (optional)
```

### Naming Conventions

**Main Script:**
- **Recommended**: `<SkinName>.csx` (e.g., `MySkin.csx`)
- **Legacy compatible**: `Skin.csx`
- Other `.csx` files (excluding `*Transformer.csx`) are also recognized

**Mania Transformer:**
- **Recommended**: `Mania<SkinName>Transformer.csx` (e.g., `ManiaMySkinTransformer.csx`)
- **Legacy compatible**: `ManiaTransformer.csx`

### Script Conventions

- **Do not write `namespace`**: `.csx` scripts should use global namespace
- **Must provide `CreateInfo()` static method**: Returns a `SkinInfo` object
- **Constructor signature**: Must have `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` constructor

## 3. Discovery and Loading Process

Implementation: `osu.Game/Skinning/SkinManager.cs`

### Scanning Phase

1. Scan `EzResources/ScriptedSkin/*` subdirectories
2. Each subdirectory searches for main script (priority from high to low):
   - `<DirectoryName>.csx` (script matching directory name)
   - `*Skin.csx` (first one sorted by filename)
   - `Skin.csx`
   - Other `.csx` files (excluding `*Transformer.csx`)
3. Read script metadata:
   - Prefer calling `CreateInfo()` static method
   - Otherwise infer through type reflection
4. Generate virtual `SkinInfo`:
   - `ID`: Stably generated from directory name (MD5 hash)
   - `Hash`: Stores directory name for path reverse lookup
   - `InstantiationInfo`: Points to `Skin` subclass type

### Loading Phase

5. Display in skin selection list with format: `[Script] {Name} {Creator}`
6. When user selects:
   - Compile `.csx` script using Roslyn
   - Instantiate `Skin` subclass via reflection
   - Automatically inject fallback resource store from script directory
7. Load resource files from same directory:
   - `skin.ini`: Parsed as `Configuration`
   - `{GlobalSkinnableContainers}.json`: e.g., `MainHUDComponents.json`
   - Textures, sound effects, and other asset files

## 4. In-Game Display Name Rules

Implementation: `osu.Game/Skinning/SkinInfo.cs`

Scripted skin display name uses fixed template:

```
[Script] {Name} {Creator}
```

Where:

- Only scripted skins use this template
- `Name` and `Creator` come from `SkinInfo` returned by script's `CreateInfo()`
- `Creator` is automatically `TrimEnd()` when empty, leaving no trailing spaces
- Examples: `[Script] MySkin AuthorName` or `[Script] MySkin` (when no author)

## 5. Protected Mode

Scripted skins can set `Protected = true`, behaving consistently with built-in protected skins.

### Configuration

Set in `CreateInfo()`:

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "MySkin",
    Creator = "Author",
    Protected = true,  // Enable protection mode
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

### Effects

- When `Protected = true`, editor modifications first go through `EnsureMutableSkin()` to create a copy
- Does not directly modify original skin files
- Suitable for distributing unmodifiable skin templates

## 6. Mania Transformer Mechanism

Implementation: `osu.Game.Rulesets.Mania/Skinning/Scripted/ManiaScriptedSkinTransformer.cs`

### How It Works

When entering Mania mode, the system searches for Mania-specific transformers in the same directory as the main script:

1. `Mania{MainScriptStem}Transformer.csx` (e.g., if main script is `MySkin.csx`, looks for `ManiaMySkinTransformer.csx`)
2. `ManiaTransformer.csx`

If found, creates transformer instance; otherwise falls back to main skin default behavior.

### Transformer Responsibilities

- Inherit from `SkinTransformer` class
- Override `GetDrawableComponent` to provide Mania-specific components
- Override `GetConfig` to provide Mania-specific configurations (e.g., column width, hit position)
- Delegate unhandled requests to `base` to fall back to main skin

### Example Scenarios

- Customize Mania lane backgrounds
- Adjust hit position and style
- Customize combo counters, key feedback, and other HUD elements
- Set column width, spacing, and other layout parameters

## 7. Hot Reload Mechanism

Implementations:

- `osu.Game/EzOsuGame/ScriptedSkin/HotReloadManager.cs`
- `osu.Game/EzOsuGame/ScriptedSkin/ScriptFileWatcher.cs`
- `osu.Game/Skinning/SkinManager.cs`

### Automatic Reload

- Monitors all `.csx` file changes under `EzResources/ScriptedSkin/`
- Automatically triggers reload after file save (debounce delay 500ms)
- Displays error messages in logs when reload fails
- Immediately applies new skin after successful reload, no game restart needed

### Manual Reload

Can be triggered via code:

```csharp
await SkinManager.TriggerScriptReload(scriptPath);
```

### Development Workflow

1. Edit `.csx` file
2. Save file
3. Wait approximately 0.5 seconds for automatic reload
4. See effects immediately in-game
5. If errors occur, check runtime log, fix, and resave

## 8. Complete Examples

Refer to `docs/TestScriptedSkin/` directory:

- `TestScriptedSkin.csx`: Main skin script demonstrating basic structure and HUD customization
- `ManiaTestScriptedSkinTransformer.csx`: Mania-specific transformer
- `skin.ini`: Skin configuration file

These example files are standard templates of current best practices, ready to copy and modify.
