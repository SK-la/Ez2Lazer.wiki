# Scripted Skin Documentation Index -English

Scripted skin related documentation in the `docs` directory is indexed here.

## Documentation List

- **SCRIPTED_SKIN_OVERVIEW.md**: System overview and naming/loading rules (must read)
- **SCRIPTED_SKIN_API.md**: Interface and key class API reference
- **SCRIPTED_SKIN_USAGE.md**: Step-by-step usage guide from scratch and common issues

## Example Files

The [`TestScriptedSkin/`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin) directory contains complete runnable examples:

- [`TestScriptedSkin.csx`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin/TestScriptedSkin.csx): Main skin script demonstrating basic structure and HUD customization
- [`ManiaTestScriptedSkinTransformer.csx`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin/ManiaTestScriptedSkinTransformer.csx): Mania-specific transformer
- [`skin.ini`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin/skin.ini): Skin configuration file

These examples are standard templates of current best practices, ready to copy and modify.

## Quick Start

### Core Concept

The current scripted skin implementation **directly inherits the `Skin` class**, rather than implementing special interfaces.

### Basic Steps

1. Create directory at `EzResources/ScriptedSkin/<FolderName>/`
2. Create `<FolderName>.csx` main script file
3. Inherit `Skin` class and provide `CreateInfo()` static method
4. Launch game, select `[Script] <Name> <Creator>` skin

### Key Rules

- **Root directory**: `EzResources/ScriptedSkin/<FolderName>/`
- **Main script recommended**: `<FolderName>.csx`
- **Mania script recommended**: `Mania<FolderName>Transformer.csx`
- **Legacy compatible**: `Skin.csx`, `ManiaTransformer.csx`
- **Do not write namespace**: `.csx` uses global namespace
- **Must provide CreateInfo()**: Returns `SkinInfo` metadata
- **In-game display name template**: `[Script] {Name} {Creator}` (`Creator` trailing space automatically omitted when empty)

## Next Steps

- Read **SCRIPTED_SKIN_OVERVIEW.md** to understand system workings
- Check **SCRIPTED_SKIN_USAGE.md** to start creating your first scripted skin
- Reference example code in `TestScriptedSkin/`
