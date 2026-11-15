# Ez Skin Editor (English)

[中文](./Ez-皮肤编辑器-中文) | [English](./Ez-Skin-Editor-English)

## What it is

The **Ez Skin Editor** is a visual layout tool separate from the official HUD skin editor. It adjusts Ez HUD widgets, scene appearance, beatmap preview layers, and some skin parameters. It can hand off to the official editor, but only one editor session is active at a time.

Built-in skin assets and `EzResources` are still documented under [Skin System](./Skin-System-English). For scripted skins, see [Scripted Skin](./SCRIPTED_SKIN_README-English).

## How to open

- Open the **official skin editor** from settings or gameplay, then use the scene bar and menus to reach **Ez Skin** scene groups.
- In-game **`Ctrl+F10`** still opens skin editing quickly (same mutual-exclusion rules as the official entry).
- On song select, the main menu, and similar screens, the scene bar can switch between **Ez Skin** and **official HUD** preview groups.

The global top bar stays hidden for the editor session. On exit, unsaved changes are listed by **skin / theme / global layer** before writing `EzSkin.json`.

## Scenes and navigation

- **Scene library**: grouped by workflow (gameplay, song select, results, music player, etc.). Scenes follow the active ruleset beatmap; Mania supports loop-map preview.
- **Auxiliary scene bar** and **grouped top scene tabs** keep long lists readable; sidebar navigation matches settings sub-navigation styling.
- **Menu bar**: unified playback, ruleset, and skin switching so intros do not accidentally force osu! preview rulesets.
- **Official HUD**: scene sidebar HUD layer toggles and a clearer **Official HUD** entry.
- A **loading overlay** appears when scenes are swapped or reattached; endless preview seeks once per lap after completion to reduce hitching.

## HUD layout editing

- Edit HUD **blueprints** directly in gameplay scenes: click, marquee select, drag, snap alignment.
- **Transform handles**: rotate, uniform scale, flip; **anchor / origin** menus for fine tuning.
- Browse the component library in skin-specific groups; use the **visual component picker** to select instances in the scene.
- **Gameplay** viewport and size/colour scenes are merged; texture settings reuse resource discovery.
- HUD edits stay in a **session draft** until **Apply**; drag-to-delete follows the same draft model.

## Beatmap preview scene

- **Full-map preview** with zoom and timeline drag; density behaves like the song-select wedge (raising density mainly stretches time).
- **Preview layers** can be toggled and edited; Mania full-map preview supports configurable **lane background colours**.
- Note comparison and note colouring flows are streamlined; the preview panel skips accidental global scroll-to-volume binding.

## Appearance and note colouring

- Notes default to **true recolour** (luma-preserving formula); **white-only tint** and **soft strength falloff** are supported.
- Appearance and note scenes include a **colour previewer**: click cells to apply algorithm range and strength.
- **GrooveLight** defaults to additive blending with same-layer overlap fixed.

## Clipboard and Edit menu

- Standard **undo / redo / cut / copy / paste / clone**.
- Skin-only options (e.g. SBI note corner radius) sit in skin-specific categories.

## Relation to Ez Pro parameter tabs

Left **Ez Pro component picker** and right **Settings / Custom** tabs remain under [Skin System](./Skin-System-English). The Ez Skin Editor focuses on **scene HUD layout** and **preview layers**; the tabs focus on Ez Pro resource parameters.

## Notes

- `EzSkinSettings.ini` and `EzSkin.json` serve different roles: parameters vs layout/theme layers.
- After a version upgrade, a one-time “skin config read failed” prompt usually clears after opening the editor and saving once.
- See [Releases](https://github.com/SK-la/Ez2Lazer/releases) from `2026.1102.0-ez2lazer` onward for detailed changelogs.