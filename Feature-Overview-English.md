# Feature Overview (English)

[中文](./功能总览-中文) | [English](./Feature-Overview-English)

This page groups Ez2Lazer capabilities by feature area, so you can read docs by workflow instead of raw release timeline.

## Core Areas
- [Song Select](./Song-Select-English): chart and hitsound previews, song branch libraries and filters, plus Sunny SR4 and KeyPattern analysis axes.
- [Game Settings](./Game-Settings-English): Ez chart analysis, score bonus, turntable axis, turbo mode, main menu and visualizer settings, and results replay export.
- [Skin System](./Skin-System-English) / [Ez Skin Editor](./Ez-Skin-Editor-English): scene HUD layouts, full-map preview layers, note colouring, and persistent legacy and external skins.
- [Mod System](./Mod-System-English): key conversion, PS generation, Community/LA extensions, Mania **EXT**, Catch **touch move**, and horizontal and vertical mod picker layouts.
- [HUD Widgets](./HUD-Widgets-English): judgement statistics, score components, radar charts, dynamic sprites, lane sliders, and the results HitResult Offset control.
- [Mania Skills System](./Mania-Skills-System-English): local SSR / CSI / Sunny SR4 / KeyPattern / ChartDan / DualPanel skill portrait in song select and Local Profile.
- [Desktop Pet](./Desktop-Pet-English): fullscreen pet layer outside skins, packs of frame folders, per-scene toggles and pet.json rules.
- [Chart Editor](./Chart-Editor-English): 18K support, timeline and interaction improvements, A-B loop mode.
- [Judgement and Health](./Judgement-and-Health-English): HitMode/HealthMode aligned with multiple rhythm game modes, with corresponding special mechanics.
- [Local Account](./Local-Account-English): supports local accounts, any account can use local custom avatars.
- [Experimental Features](./Experimental-Features-English): sub-frame compensation, latency/clock surveys, per-driver audio latency checks, selectable **GC type** (Server / Workstation), etc.

## Table Index
- [Judgement and Health Tables](./HitMode-&-HealthMode-Tables): HitMode/HealthMode numeric tables for quick lookup.
- [HitResultScore Tables](./HitResultScore-Tables-English): EzHUDHitResultScore judgement score mapping tables.

## Suggested Reading
1. Start with [Installation Guide (English)](./Installation-Guide-(English)).
2. Then read [Game Settings](./Game-Settings-English) and [Judgement and Health](./Judgement-and-Health-English).
3. Continue with [Mod System](./Mod-System-English) and [Skin System](./Skin-System-English).

## New Architecture
- [Architecture Overview](./Architecture-Overview-English): Layered architecture overview — Mania Judgement Framework, Timeline Service, Tournament Service.
- [Mania Judgement Framework](./Mania-Judgement-Framework-English): Pluggable judgement strategy registry supporting BMS/O2Jam/EZ2AC/Malody Hot-switchable HitModes.
- [Timeline Service](./Timeline-Service-English): Score timeline O(log n) snapshot building, caching, sub-frame correction.
- [Tournament Service](./Tournament-Service-English): Local multi-score ghost comparison, Three-Pillar HUD / Leaderboard engine.
- [Ez Client Realm architecture](./EzClientRealm-架构-中文) (中文): single-file `client.realm` extension, dual schema versions, and data placement.
- [Mania Skills System](./Mania-Skills-System-English): SSR / CSI / ChartDan / DualPanel player surface and storage.

## Other recent capabilities
- **Aspire**: osu! ruleset imports and plays Aspire beatmaps (path/duration aligned with StableClassic semantics).
- **Startup and settings**: observable settings preload sections, Framework ReadyToRun and startup diagnostics; settings sub-navigation always visible.

## Version Scope
- Current release: `2026.1122.0-ez2lazer`; upstream baseline `2026.1117.0-lazer`. The client uses .NET 11 / C# 15 with net11 Runtime Async enabled by default.
- Docs are maintained by feature area, not as a chronological changelog dump; Realm version numbers live in [Ez Client Realm architecture](./EzClientRealm-架构-中文).
- For full changelog details, check [Releases](https://github.com/SK-la/Ez2Lazer/releases).
