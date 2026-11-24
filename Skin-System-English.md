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

## Legacy and External Skins

- Importing legacy skin folders deduplicates archives and persists folder metadata. Edits to external skin folders can be saved and written back.
- External skins store instantiation information per folder, so separate folders do not overwrite each other. Retro external skins support loading and write-back, with compatibility for legacy types.

## Skin Editor

The full **Ez Skin Editor** (scene library, HUD blueprints, beatmap preview layers, colour previewer, etc.) is documented in **[Ez Skin Editor](./Ez-Skin-Editor-English)**. This section keeps Ez Pro / SBI built-in parameter tabs inside the official editor.

### Ez Pro Skin Tab (New Left Tab)
- The left picker writes the current skin config by component type: Note, Stage, Panel, EarlyLate, judgement, combo, ColumnLight.
- EarlyLate, judgement, and combo write that HUD widget's theme. They do not change the global GameTheme. The global theme remains the apply-to-all entry.

### Ez Skin Settings Tab (New Right Tab)
- Custom dynamic dropdown: Dynamically refreshes dropdown options based on resource pack content.
- Dedicated/global judgement line position, lane width, special lane width multiplier, etc.
- Throw-skin tail: enable the pseudo tail first, then pick a distance step (UI 0–8, `(step / 32) × BPM`). 0 is off. The choice is locked when entering play. With dynamic throw off, the whole play uses the main BPM beat length; with it on, the distance follows the live beat length.

### Ez Skin Custom Tab (New Right Tab)
- Provides better custom skin color mechanisms, used in conjunction with column types.
- Column types: Configure classification for each column based on different KeyModes. For example, Type S columns are treated as special columns and affected by the special lane width multiplier.
- Background color blur and darkening for better background adaptation.
- Panel skew transformation for skewed track effects (usage results are not optimal yet; detailed tuning needed in the future).

## [EzResources Library]() — Custom Features
> Skin resource pack path is located in the `EzResources` folder within the data directory.
> If you cannot find the `EzResources` folder, refer to [Installation Guide (English)](./Installation-Guide-(English))

### Ez Pro Skin Custom Features

- Custom notes, judgement images, the stage plate, a Panel background, and column key lights.
- `EzResources/note` for notes. At minimum, one white note such as `EzResources/note/air/whitenote/000.png`. EzPro builds the long note from it, then applies column colours.
- `EzResources/Stage/{stage}/` is one foreground set. Folders directly under `Stage/` can be renamed; nested folder and file names must match a built-in set. The list refreshes when settings open.
- `EzResources/Panel/{name}.png` is one image for the whole stage. Only png is listed. When selected, it scales to the total column width, sits with its bottom on the judgement line, and draws under column blur. Column blur above 0 blurs the beatmap background and this image together; 0 draws it sharp. The colour setting includes alpha and is multiplied onto the image before blur. Default is opaque white. **None** draws nothing.
- `EzResources/ColumnLight/{set}/` is the key light. The old `Column/` path is no longer used. Lookup stays inside the selected subfolder: the column type first, then S, E, P, B, A, then `ColumnLight`. If none of those exist, nothing is shown. Built-in art is used only when `EzColumnLight` still has no match.
- `EzResources/GameTheme/{theme}/` holds judgement, combo, and Early/Late art. Theme names are a built-in enum. A new folder does not add a theme. Frame lookup is below.
- `EzResources/JudgementLine/JudgementLine_{name}.png` holds stage judgement line art, stored flat like `Panel`. A line shipped inside the stage folder takes precedence; with neither, nothing is drawn. The list refreshes when settings open.

### Frame lookup

With no frame template, lookup stops at the first hit. Notes, stage sequences, column lights, judgement, combo, and the full-combo clip all use this order.

1. Bare frames in a subdirectory: `{name}/000` (three digits), then `{name}/0` (one digit).
2. Hyphen frames inside that subdirectory: `{name}-`, then `{name}_`, three digits before one digit.
3. Same-level hyphen frames in the parent directory: `{name}-`, then `{name}_`, with the same digit order.
4. One still image under the resource name. For the same stem, png wins over jpg, jpeg, then gif. A gif keeps its extension, because the texture loader does not probe gif on its own.

Frame indices accept `{0}` and `{000}` only. `{00}` is not a frame index. Separators are `-` and `_` only.

A non-empty frame template skips the four steps and looks up that one pattern. On a miss it takes one still image by resource name. A `/` before the placeholder is a subdirectory, so `{result}/{000}` only loads the sequence starting at `name/000`.

Judgement art has one name step before that: the current HitMode resource name is probed first, then the fallback name.

### Lists you can add to

The list is read from disk when that settings section opens. A folder created while the game is running shows up after the section is opened again.

| List | Path | Can you add or remove entries? |
| --- | --- | --- |
| Note Set | One folder level under `EzResources/note/` | Yes. The folder name is the entry. |
| Stage Set | One folder level under `EzResources/Stage/` | Yes, including renames. Files inside the set must still match a built-in set. |
| Panel | `EzResources/Panel/*.png` | Yes. Only png is listed. The file name without the extension is the entry. |
| Judgement Line | `EzResources/JudgementLine/JudgementLine_*.png` | Yes. Only png is listed; the name with the `JudgementLine_` prefix removed is the entry. **No override** uses only the judgement lines declared by each stage layout. |
| Column Set | One folder level under `EzResources/ColumnLight/` | Yes. |
| Modify path | Every subdirectory under `EzResources/Modify/` | Yes. Read when `EzHUDSpritePlus` settings open. |
| Modify sprite name | Images in the current Modify directory | Yes. Reread when the path or frame template changes. |

Lists that do not grow from a new folder:

- **GameTheme / judgement, combo, and EarlyLate fonts**: the dropdown is a built-in enum. A folder under `EzResources/GameTheme/` whose name the program does not already know does not become a theme. The left picker only shows enum names that also exist on disk.
- Column width and the special-column factor also size the panel columns, the key counter, and the timing columns.
- For Ez Pro-based custom skins, see [Video Introduction](https://www.bilibili.com/video/BV14GDXBXEcg/?spm_id_from=333.1387.homepage.video_card.click)

### Stage `layout.json`

Each stage set has `EzResources/Stage/{stage}/Stage/layout.json`. Without that file, or without `meter`, the stage plate is not drawn.

Coordinates are source pixels with Y up. Both X and Y are flipped when drawn.

#### Common properties

Every part accepts these fields. Omit any of them and the default is used.

| Field | Role |
| --- | --- |
| `path` | Image or animation prefix for that part, relative to `Stage/{stage}/Stage` (`score` / `combo` are relative to `Stage/{stage}`). Omit it to keep that slot's original file. |
| `x` / `y` | Position. |
| `rotation` | Static rotation in degrees, **clockwise on screen**. Unity is counter-clockwise, so the exporter already negated it. |
| `pivotX` / `pivotY` | Rotation pivot, same coordinate space as `x` / `y`. Omit to rotate around the part's own position. |
| `order` | Layer order, higher is in front, taken from Unity's `SortingOrder`. Omit for the slot's default. |

#### Slots

| Field | Role |
| --- | --- |
| `body` / `back` / `grooveLight` / `overObject` / `character` | Fixed slots. |
| `meter` | Health gauge. Includes `gauge`, `bright`, and `mask`, in the same coordinates as the body. |
| `judgementLine` | Judgement line artwork, see below. |
| `parts` | Extra images outside the fixed slots. `path` is required. Names are not branched by skin. |
| `score` / `combo` | Score and max combo printed on the stage (not the HUD live combo). Each has its own `enabled`. |
| `keys` | Key artwork, see below. |

#### Stage-level settings

| Field | Role |
| --- | --- |
| `designWidth` | Design width of the stage art, default 412. Column width is mapped to stage scale through it, so custom stages may use another width. |
| `keyPressFps` | Key animation frame rate (FPS), shared by keybase and keypress. Default 3.75, equivalent to the old fixed frame length. |
| `keysColumnWidth` | Per-key-mode switch that scales key art to the column width, e.g. `{ "7": true, "9": true, "10": true }`. Enabled modes use the in-game column width as the key art width and keep the source height; undeclared modes keep the source pixel size. |

#### Judgement line

```json
"judgementLine": { "path": "JudgementLine", "x": 0, "ratio": 0.2278 }
```

`ratio` is the judgement line's normalised height inside the **body image**, measured from its bottom edge: 0 is the bottom, 1 is the top. It is also the scale anchor for the whole stage plate, so changing column width or canvas scale never separates the artwork from the judgement line. Default is `246 / 1080`.

Artwork lookup order: the stage's own `path` → the one selected under `EzResources/JudgementLine/` → nothing. This is the only part without a `y`; its vertical position comes from `ratio`.

#### Keys `keys`

```json
"keys": {
  "5": [
    { "path": "1KeyBase", "x": -164.6, "y": -336.5 },
    { "path": "2KeyBase", "x": -82.3,   "y": -336.5 }
  ]
}
```

- The key is the key count (`"4"`, `"5"`, …); the value lists one entry per column, in column order.
- `path` is a **base-image prefix** with no frame index: `{prefix}_0`, `{prefix}_1`, … are collected automatically into an animation, so adding frames or changing index width needs no layout change.
- The pressed image is not stored separately; it is derived by replacing `Base` with `Press` in the prefix. Stages that do not follow that naming simply show no pressed layer.
- Key folders are named like the body (`_8key`, `_8tkey`, …) and contain `keybase` / `keypress`. If the current key count has no folder, other `*key` folders are searched, which is how 7/9/10 reuse the 5K art.

Key-count folders: use the folder that matches the current key count. If it is missing, search the same odd/even group first (down to 4K, then upward), and only then the other parity. 7K therefore falls back to 5K before 6K.

Borrowed key art is sized for the source key count's column spacing and overlaps when drawn as-is: declare the key count in `keysColumnWidth` as `true` to take the in-game column width as the key art width, keeping the source height. Do not enable it for full-canvas stages (every column `x` identical).

#### Score / combo

`score` / `combo` `path` is relative to `Stage/{stage}`. A shared glyph set uses `number`; split sets use `number/score` and `number/combo`. When the declared path cannot be read it falls back through `number/score` (or `number/combo`) to `number`. The units digit shares the body's coordinate space; the next digit is at `x + spacing`.

To tilt a digit group use `rotation` together with `pivotX` / `pivotY`. The pivot must be the group's root node, not the units digit: rotating only the digit shifts the whole group sideways.

#### Layer order

Unity's `SortingOrder` differs per stage (`GrooveLight` ranges from 10 to 15), so draw order comes from `order` rather than a fixed sequence. All parts are collected first, then added in a stable sort by `order`; same-order parts keep the default relative order. Defaults: `back` 2, `body` 10, `keys` 11, `grooveLight` 12, `meter` 12, `overObject` 12, `character` 13, `score` / `combo` 14, `judgementLine` 14.

A single-frame GrooveLight or gauge light breathes in alpha. Multi-frame art still plays as a sequence.

### HUD Component Custom Features

- For example, `EzHUDSpritePlus` allows custom sprite sheets with customizable dynamic frame filename templates, BPM-synchronized animation speed, etc.
- This is just an example. Please check components starting with EzHUD in-game for more widgets. More customizable components will be gradually added in the future.

### C# Scripting Skin Custom Features
> README：[Scripted Skin Documentation Index](./SCRIPTED_SKIN_README-English)
>
> System Description and Naming/Loading Rules (Required Reading): [Scripted Skin Overview Documentation](./SCRIPTED_SKIN_OVERVIEW-English)
>
> Interface and key class API reference: [Scripted Skin API Documentation](./SCRIPTED_SKIN_API-English)
>
> Getting started and ：[Scripted Skin User Guide](./SCRIPTED_SKIN_USAGE-English)

## Access Points
- `Settings -> Skin` and `Skin Editor`
- Resource directories under `EzResources` path (named according to component conventions)

## Notes
- Some features are skin-specific. Pay attention to setting item prefixes or hover over components to view tooltip information for more details.
- Legacy imported skins have less extensibility compared to Ez Pro. Consider using Ez Pro as a base to create your own customized version.
- Ez Pro-based custom skin features are subject to modification and enhancement at any time. Refer to actual in-game content.
- If you see a "Failed to load skin configuration" prompt right after entering the game, it means your local skin configuration is outdated. You can ignore it and directly enter the skin editor to preview and save once (this usually resolves the issue).
