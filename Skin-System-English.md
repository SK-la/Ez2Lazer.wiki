# Skin System (English)

[中文](./Skin-系统-中文) | [English](./Skin-System-English)

## What It Is
Ez2Lazer provides an independent skin system separate from the original, focusing on Mania scene performance and highly customizable HUD resources.

- More features can be explored in-game. These features are subject to continuous improvement. This page only describes some of the key features.

## New Built-in Skins

- **Built-in EzPro Skin**: The most comprehensive skin foundation with high customization capabilities, maintaining performance while offering rich extended features.
- **Built-in SBI Skin**: (Pure code-generated graphics) Power Bond skin, a solid-color skin suitable for top-tier minimalist players. Everything pursues simplicity and high performance, retaining only basic corner radius adjustment and note size adjustment capabilities.
- **Built-in Ez2 Skin**: (Pure code-generated graphics) The original Ez2Lazer built-in skin.
- All three built-in skins feature unique event subscription mechanisms that effectively reduce performance pressure in high KPS scenarios (e.g., 10k full key sound, Full LN charts, at peak 80 KPS, frame drop situations can be reduced by more than 50%).

## Skin Editor

### Improvements
- When entering the skin editor, the scene maintains the original display aspect ratio scaling for better layout organization.
- Added deserialization protection during skin loading to reduce failure prompts after version changes.

### Ez Pro Skin Tab (New Left Tab)
- Left-side tab for visually switching EzPro skin notes and stage panels. More visualizable resources will be gradually added in the future.

### Ez Skin Settings Tab (New Right Tab)
- Custom dynamic dropdown: Dynamically refreshes dropdown options based on resource pack content.
- Dedicated/global judgement line position, lane width, special lane width multiplier, etc.
- Throw skin toggle for quick throw skin effects, with customizable distance for LN tail throw.

### Ez Skin Custom Tab (New Right Tab)
- Provides better custom skin color mechanisms, used in conjunction with column types.
- Column types: Configure classification for each column based on different KeyModes. For example, Type S columns are treated as special columns and affected by the special lane width multiplier.
- Background color blur and darkening for better background adaptation.
- Panel skew transformation for skewed track effects (usage results are not optimal yet; detailed tuning needed in the future).

## [EzResources Library]() — Custom Features
> Skin resource pack path is located in the `EzResources` folder within the data directory.
> If you cannot find the `EzResources` folder, refer to [Installation Guide (English)](./Installation-Guide-(English))

### Ez Pro Skin Custom Features

- Supports custom notes, judgement images, stage panels, and lane key lights (instant lighting on press).
- `EzResources/note` for custom notes. At minimum, you need one white note image when creating custom skins, such as `EzResources\note\air\whitenote\000.png`. Internal processing mechanisms can nearly perfectly generate matching Long Notes. Combined with custom color schemes, you can quickly create your own skin.
- `EzResources/Stage` for stage panels (will be enhanced with more user-friendly dynamic extensions in the future).
- `EzResources/GameTheme` for judgement images, combo numbers, score numbers, etc.
- For Ez Pro-based custom skin features, see [Video Introduction](https://www.bilibili.com/video/BV14GDXBXEcg/?spm_id_from=333.1387.homepage.video_card.click)

### HUD Component Custom Features

- For example, `EzHUDSpritePlus` allows custom sprite sheets with customizable dynamic frame filename templates, BPM-synchronized animation speed, etc.
- This is just an example. Please check components starting with EzHUD in-game for more widgets. More customizable components will be gradually added in the future.

### C# Scripting Skin Custom Features
> README：[Scripted Skin Documentation Index](./ScriptedSkin/SCRIPTED_SKIN_README-English)
>
> System Description and Naming/Loading Rules (Required Reading): [Scripted Skin Overview Documentation](./ScriptedSkin/SCRIPTED_SKIN_OVERVIEW-English)
>
> Interface and key class API reference: [Scripted Skin API Documentation](./ScriptedSkin/SCRIPTED_SKIN_API-English)
>
> Getting started and ：[Scripted Skin User Guide](./ScriptedSkin/SCRIPTED_SKIN_USAGE-English)

## Access Points
- `Settings -> Skin` and `Skin Editor`
- Resource directories under `EzResources` path (named according to component conventions)

## Notes
- Some features are skin-specific. Pay attention to setting item prefixes or hover over components to view tooltip information for more details.
- Legacy imported skins have less extensibility compared to Ez Pro. Consider using Ez Pro as a base to create your own customized version.
- Ez Pro-based custom skin features are subject to modification and enhancement at any time. Refer to actual in-game content.
- If you see a "Failed to load skin configuration" prompt right after entering the game, it means your local skin configuration is outdated. You can ignore it and directly enter the skin editor to preview and save once (this usually resolves the issue).
