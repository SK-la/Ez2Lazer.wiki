# Game Settings (English)

[中文](./游戏设置-中文) | [English](./Game-Settings-English)

## What It Is
Game Settings is the central entry point for Ez2Lazer-specific systems and behavior toggles.

## Implemented Features
- Ez sections group gameplay-impacting options with clearer warnings/tooltips.
- Supports custom osu data path while keeping compatibility with official data layout.
- Includes practical toggles for storyboard scaling, cache cleanup and analysis warmup.
- Local account flow supports login-state persistence for offline usage.
- Stability protections were added in multiple modules (deserialization/guard handling).

## Where to Use
- `Settings -> Ez` for Ez-specific controls.
- `Settings -> Audio/Graphics` for latency, framerate and rendering behavior.
- `Settings -> Background` → background source **Pixiv follow feed** (see [Pixiv Menu Background](./Pixiv-Menu-Background-English))

## Notes
- Path changes usually require restart.
- Backup realm/sqlite files before destructive rebuild operations.
