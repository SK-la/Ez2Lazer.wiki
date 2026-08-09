# Game Settings (English)

[中文](./游戏设置-中文) | [English](./Game-Settings-English)

## What It Is
Game Settings is the central entry point for Ez2Lazer-specific systems and behavior toggles.

## Implemented Features
- **Turbo mode**: a single switch that suppresses per-frame cost outside the skin to raise frame rate. See below.
- Ez sections group gameplay-impacting options with clearer warnings/tooltips.
- Supports custom osu data path while keeping compatibility with official data layout.
- Includes practical toggles for storyboard scaling, cache cleanup and analysis warmup.
- Local account flow supports login-state persistence for offline usage.
- Stability protections were added in multiple modules (deserialization/guard handling).

## Where to Use
- `Settings -> Ez` for Ez-specific controls.
- `Settings -> Audio/Graphics` for latency, framerate and rendering behavior.
- `Settings -> Background` → background source **Pixiv follow feed** (see [Pixiv Menu Background](./Pixiv-Menu-Background-English))

## Turbo Mode
Location: `Settings -> Ez -> Turbo mode`. The goal is a higher in-game frame rate, and through that, lower latency.

What gets suppressed while it is on:

- Storyboard and video (never created rather than merely hidden), background dimmed to the point it stops drawing, background blur
- Lighten during breaks, hit lighting, star fountains, key overlay, gameplay leaderboard, beatmap comments
- Main menu parallax, seasonal backgrounds, song select background blur, menu background source forced to skin
- Acrylic UI, column blur, and the score race service is made inert

Behaviour:

- **Active everywhere**, rather than toggling as you enter and leave gameplay. Suppressed settings appear greyed out and labelled as managed by turbo mode.
- Turning it off restores your original values. Those values are written to disk before anything is overwritten, so they are restored automatically on next launch even if the game exits abnormally.
- It does **not** lower any thread rate and does **not** cap frames — both would work against the goal of lower latency.
- Column blur is part of the stage look, and is the only item that changes skin appearance.
- Ez analysis on-the-fly calculation and SQLite access are **not** affected; they only influence song select smoothness, not gameplay frame rate.

## Notes
- Path changes usually require restart.
- Backup realm/sqlite files before destructive rebuild operations.
- While turbo mode is on, the settings it manages cannot be edited by hand (they are greyed out). Turn turbo mode off first.
