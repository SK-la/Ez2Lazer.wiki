# Feature Overview (English)

[中文](./功能总览-中文) | [English](./Feature-Overview-English)

This page groups Ez2Lazer capabilities by feature area, so you can read docs by workflow instead of raw release timeline.

## Core Areas
- [Song Select](./Song-Select-English): chart preview, analysis charts, song branch library, enhanced filtering/sorting, full sound preview.
- [Game Settings](./Game-Settings-English): Ez chart analysis, display enhancements, virtual latency correction, custom grade thresholds, unique speed adjustment mechanisms, turbo mode for suppressing non-skin cost, etc.
- [Skin System](./Skin-System-English): EzPro/SBI/Ez2 and other new powerful built-in skin systems with stronger editor support, visual resource switching, and enhanced customization.
- [Mod System](./Mod-System-English): rich key conversion, PS chart generation, special gameplay, special mechanics, chart content conversion, randomization, slice loop practice, etc.
- [HUD Widgets](./HUD-Widgets-English): judgement statistics, score components, radar charts, dynamic sprites, offset display and many other visualization controls.
- [Mania Skills System](./Mania-Skills-System-English): local SSR / CSI / ChartDan / DualPanel skill portrait in song select and Local Profile.
- [Desktop Pet](./Desktop-Pet-English): fullscreen pet layer outside skins, packs of frame folders, per-scene toggles and pet.json rules.
- [Chart Editor](./Chart-Editor-English): 18K support, timeline and interaction improvements, A-B loop mode.
- [Judgement and Health](./Judgement-and-Health-English): HitMode/HealthMode aligned with multiple rhythm game modes, with corresponding special mechanics.
- [Local Account](./Local-Account-English): supports local accounts, any account can use local custom avatars.
- [Experimental Features](./Experimental-Features-English): judgement clock sub-frame compensation, latency survey tracking, game clock investigation, etc.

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

## Version Scope
- Current code base merges upstream `2026.911.0-tachyon` (includes .NET 10).
- Docs are maintained by feature area, not as a chronological changelog dump; Realm version numbers live in [Ez Client Realm architecture](./EzClientRealm-架构-中文).
- For full changelog details, check [Releases](https://github.com/SK-la/Ez2Lazer/releases).
