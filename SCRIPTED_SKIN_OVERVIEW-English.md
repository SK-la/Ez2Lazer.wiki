# Scripted Skin Overview Documentation -English

This document describes the actual behavior of the scripted skin feature in the current branch (code is authoritative).

## 1. Objective

Scripted skins allow customization of the game through `.csx` C# scripts placed in `EzResources/ScriptedSkin/`. The game discovers and loads them automatically. The same directory can contain traditional skin files such as `skin.ini`, layer `*.json` files, and assets.

**Security warning:** scripts run in the game process with your user privileges. They can read and write files, start processes, and use the network. There is no sandbox. Enable only scripts from sources you trust. Restart the game after changing the setting. When disabled, the script folder is not scanned. When enabled, the list shows folder names and a script is compiled and run only after that skin is selected.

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

After you enable scripted skins and restart, the game scans `EzResources/ScriptedSkin/` for a main script in each subfolder. It checks for a matching `<DirectoryName>.csx`, then `*Skin.csx`, then `Skin.csx`, and finally other `.csx` files excluding transformers.

When you select the skin, the game compiles the script with Roslyn, reads `CreateInfo()`, instantiates the `Skin` subclass, and loads `skin.ini`, HUD layouts, and assets from the same folder.

## 4. In-Game Display Name Rules

The skin picker shows `[Script] <folder name>`, such as `[Script] MySkin`. The script's `CreateInfo()` supplies skin metadata when loaded. To change the picker label, rename the folder and refresh the list.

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
