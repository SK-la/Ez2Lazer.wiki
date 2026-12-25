# HUD Widgets (English)

[中文](./HUD-组件-中文) | [English](./HUD-Widgets-English)

Ez2Lazer provides general-purpose and Mania-specific HUD components, including Ez HUD and Yu HUD.

> [!IMPORTANT]
> Skin layouts that use Ez2Lazer-specific HUD components require Ez2Lazer. Include this requirement when sharing the skin.

## Implemented Features
- **Global Coordinate Sliders** and a **uniform scale slider**: every EzHUD component can be positioned in the skin editor, with scale about 0.01–10
- **Theme System**: Supports multiple font themes and color schemes (EzEnumGameThemeName)
- **Blend Modes**: Judgement graphics and score components support various BlendingMode settings
- **Animation Effects**: Components like combo counters support customizable animation types and parameters
- **Real-time Preview**: All components can be previewed and adjusted in real-time within the skin editor

## General Ruleset Components (EzOsuGame/HUD)

### Core Display Components
- **EzHUDHitResultScore**: Judgement result score display
  - Jumping scale effect replicated from Ez2Ac arcade judgement animations
  - The path template defaults to `{result}/{000}`. An empty template uses the four-step frame lookup on [Skin System](./Skin-System-English). A filled template looks up only that pattern, then one still image by resource name, and does not walk the four steps again. The current HitMode resource name is probed first, then the fallback name.
  - **Force deform** is on by default. Multiple frames loop for the deform, and the deform decides when playback ends. The deform template is chosen separately from the judgement font: Built-in is the handwritten squash; other entries are that theme's extracted judgement curves, and a theme with no curves still uses the handwritten squash. When force deform is off, the clip plays as authored and ends when it finishes.
  - Supports template naming for various HitMode judgement classifications (Lazer/Classic/EZ2AC/IIDX, etc.) with dynamic downgrade texture searching
  - Supports full combo effects (FullComboEffectEnabled)
  - Adjustable blend mode (HitResultBlendModeSetting)
  - The skin editor's left judgement picker writes this widget's theme and leaves the global GameTheme unchanged.

- **EzHUDScoreCounter**: Score counter
    - Supports theme font selection (ThemeName)
    - Adjustable opacity (AccentAlpha: 0-1)
    - Label display toggle (ShowLabel)
    - Configurable accent color (AccentColour)

- **EzHUDAccuracyCounter**: Accuracy counter
    - Supports up to 4 independent display slots: Standard/Classic/MaximumAchievable/MinimumAchievable/None
    - Configurable font types
    - Perfectly replicated Stable Mania Accuracy display

- **EzHUDRadarPanel**: Radar chart panel
    - Displays hexagonal chart of map parameters
    - Metadata mode: BPM, Star Rating, CS, OD, HP, AR
    - Xxy mode: Mania-specific, based on XxySR star rating algorithm, displaying difficulty coefficients. Bracket represents standard difficulty coefficient, indicating difficulty distribution uniformity.
    - PS mode: Mania-specific, based on PS Key Mod algorithm, displaying key type coefficients from the PS Key Mod concept, with both relative and absolute values (relative value converted to coefficient × xxySR star rating).
    - **Skill mode**: Mania-specific player SSR / pattern axes (distinct from Xxy/PS; see [Mania Skills System](./Mania-Skills-System-English))
    - Configurable background and axis line colors
    - Supports display in both song select and gameplay

- **EzHUDDanDualPanel**: Mania dan DualPanel
    - RC | LN side headlines + skillset tiles (jack/tech/speed/…)
    - Shared by song-select analysis wedge and HUD; chart ChartDan is Realm read-only
    - Empty tiles are often under clear quorum (&lt; 4); see the skills page

- **EzHUDSpritePlus**: Enhanced sprite component
    - Supports dynamic resource loading
    - Configurable path modification (ModifyPath)
    - Supports frame templates (FrameTemplate)
    - Resource paths are no longer limited to a fixed set of file extensions
    - Suitable for custom animations and effects
    - Can sync animation speed to the beat, including the final playback rate from rate-changing mods

## EzV2 results HUD

- With **Ez results V2** enabled (`Settings -> Ez`), solo results use paginated EzV2: the home page can host score, rank, play history, etc.; sub-pages host health, offset, NPS, and other analysis widgets.
- The skin editor scene library adds **Results V2** preview; temporary paging while editing; zoom keeps song select/footer aligned and restores on exit.
- New or migrated widgets include **EzResultsRankHud** (Dark Core rank), **ArgonScorePanelList** (play history), **EzHUDNpsProgress** (NPS/SV, also on the song-select wedge), and various **EzResults\*** analysis graphs. See in-game HUD lists and the skin editor library.
- Hypothesis-environment snapshots power results-editor preview and some analysis recomputation; they do not affect ranked play scores.

## Lane Slider and Results Offset

- The Ez-themed lane slider changes its value by dragging left or right and resets on click.
- A **HitResult Offset** control is available in the results footer. Drag it to adjust the offset or click to reset it.

## Mania Ruleset Components (EzMania/HUD)

HUD components specifically designed for the osu!mania ruleset, supporting multiple HitModes and judgement systems.

### Core Display Components
- **EzHUDComboCounter**: Combo counter
  - Configurable scale and jump animation effect types
  - Combo travel is applied after the glyph is scaled, so source-image pixels are not laid onto an already-shrunk digit
  - Supports external custom resources
  - Combo digits and the combo title each have an animation template. Changing the global GameTheme applies a matching template to both. The skin editor's left combo picker writes the font theme on both widgets.

- **EzHUDComboTitle**: Combo title display
  - Used to implement O2Jam-style combo title display
  - Configurable scale and jump animation effect types
  - Supports external custom resources

- **EzHUDKeyCounterDisplay**: Key counter
  - Automatically adapts to lane width and special key ratios. Created directly based on total stage panel width and adapts to setting changes.
  - Default height lines up with the Mania judgement line.

- **EzHUDHitTimingColumns**: Judgement timing column chart
  - Automatically adapts to lane width and special key ratios. Created directly based on total stage panel width and adapts to setting changes.
  - Displays judgement offset by column using moving thin lines
  - Configurable minimum judgement result (MinimumHitResult)
  - Supports marker height adjustment (MarkerHeight)

- **EzHUDHitTiming**: Judgement timing indicator
  - Displays early/late judgement offset in milliseconds with numerical and text display
  - Configurable number font (NumberFont)
  - Configurable text font (TextFont)
  - Supports displaying Early or Late separately

- **O2JamPill**: Special component for displaying pills 💊 in O2Jam HitMode
  - Supports switching between multiple icons such as pills, emojis, thumbs up, etc.

- **EzHUDCamera**: local camera preview. `Settings -> Experimental -> Enable Camera HUD` is off by default. While off, devices are not enumerated and no frames are captured or uploaded. Skin camera components do nothing until it is on. Source can be physical or virtual, with focus, exposure, white balance, target frame rate, and corner radius. A platform without a camera backend shows no picture.

## Tournament Components (EzScoreRace)

Tournament components are part of the [New Architecture - Tournament Service](./Tournament-Service-English), providing **local multi-score real-time comparison**. After pre-loading historical scores in song select, the following components compare the current play against historical ghosts during gameplay.

### Component List

- **EzHUDScoreCompareBars**: **Three-Pillar HUD** — BMS-style three-bar score comparison
  - Current play + 2 historical ghosts selected by comparison criteria
  - Each bar can bind to a different sort metric: Total Score / ACC / MaxCombo / Miss Count / Theoretical Max Score
  - Supports direction toggle (upward/downward), acrylic background blur
  - Auto-queries timeline per frame; ghost auto-freezes on game pause

- **EzHUDScoreRaceLeaderboard**: **Leaderboard** — multi-ghost list
  - Displays up to 10 historical scores
  - Supports mod filtering (same mods / all)
  - Configurable sort metrics: Theoretical Max / Total Score / ACC / Combo / Miss Count

### Architecture Background (Three Pillars)

The Three-Pillar HUD and Leaderboard both depend on the "Timeline + Tournament" two-layer service:

| Layer | Responsibility | Related Doc |
|---|---|---|
| **Timeline Service** | Converts historical scores into O(log n) queryable snapshot arrays, includes sub-frame correction | [Timeline Service](./Timeline-Service-English) |
| **Tournament Service** | Pre-loads in song select, manages cache, exposes ghost states to HUD | [Tournament Service](./Tournament-Service-English) |
| **HUD Components** | Bind ghosts and drive display per frame via game clock | This page |

**The "Three" in Three-Pillar**: The first bar is the live current play; the second and third bars are historical ghosts selected by configured metrics (e.g., highest score, highest ACC). Players can see "am I doing better or worse than last time" without any network connection.

### Access Points
- Enable "Three-Pillar Comparison" or "Leaderboard" in `Settings -> HUD`
- Adjust position, bar height/width/corner radius in skin editor
- Press `Ctrl+F10` in-game to open skin editor for real-time adjustment

## Access Points
- Configure HUD components in `Settings -> HUD` page
- Visually adjust in HUD section within skin editor
- Press `Ctrl+F10` in-game to open skin editor for real-time editing

## Notes
- Invalid judgement types are automatically hidden per active HitMode
- Some components only work in specific rulesets
- It is recommended to adjust HUD layout while the game is paused
- Three-Pillar HUD and Leaderboard are only available for the Mania ruleset; disabled for other rulesets by default
