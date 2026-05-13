# HUD Widgets (English)

[中文](./HUD-组件-中文) | [English](./HUD-Widgets-English)

## Introduction
Many new HUD components have been added, including Ez HUD, Yu HUD, and others.
These include both general-purpose components and Mania-specific components.

> **Note**: These are Ez2Lazer-exclusive HUD components. The original lazer cannot read or recognize them, which may cause the entire JSON configuration file to fail.
>
> When sharing skins exported from Ez2Lazer, please mention this limitation.

## Implemented Features
- **Global Coordinate Sliders**: All EzHUD components support precise position adjustment via sliders in the skin editor
- **Theme System**: Supports multiple font themes and color schemes (EzEnumGameThemeName)
- **Blend Modes**: Judgement graphics and score components support various BlendingMode settings
- **Animation Effects**: Components like combo counters support customizable animation types and parameters
- **Real-time Preview**: All components can be previewed and adjusted in real-time within the skin editor

## General Ruleset Components (EzOsuGame/HUD)

### Core Display Components
- **EzHUDHitResultScore**: Judgement result score display
  - Jumping scale effect replicated from Ez2Ac arcade judgement animations
  - Configurable animation frame templates (AnimationFrameTemplate)
  - Supports template naming for various HitMode judgement classifications (Lazer/Classic/EZ2AC/IIDX, etc.) with dynamic downgrade texture searching
  - Supports full combo effects (FullComboEffectEnabled)
  - Adjustable blend mode (HitResultBlendModeSetting)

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
    - Configurable background and axis line colors
    - Supports display in both song select and gameplay

- **EzHUDSpritePlus**: Enhanced sprite component
    - Supports dynamic resource loading
    - Configurable path modification (ModifyPath)
    - Supports frame templates (FrameTemplate)
    - Suitable for custom animations and effects
    - Can synchronize animation speed with BPM

## Mania Ruleset Components (EzMania/HUD)

HUD components specifically designed for the osu!mania ruleset, supporting multiple HitModes and judgement systems.

### Core Display Components
- **EzHUDComboCounter**: Combo counter
  - Configurable scale and jump animation effect types
  - Supports external custom resources

- **EzHUDComboTitle**: Combo title display
  - Used to implement O2Jam-style combo title display
  - Configurable scale and jump animation effect types
  - Supports external custom resources

- **EzHUDKeyCounterDisplay**: Key counter
  - Automatically adapts to lane width and special key ratios. Created directly based on total stage panel width and adapts to setting changes.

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

## Access Points
- Configure HUD components in `Settings -> HUD` page
- Visually adjust in HUD section within skin editor
- Press `Ctrl+F10` in-game to open skin editor for real-time editing

## Notes
- Invalid judgement types are automatically hidden per active HitMode
- Some components only work in specific rulesets
- It is recommended to adjust HUD layout while the game is paused
