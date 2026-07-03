# Mania Judgement Framework (English)

[中文](./Mania-判定框架-中文) | [English](./Mania-Judgement-Framework-English) | [Architecture Overview](./Architecture-Overview-English)

## What It Is

The Mania Judgement Framework decouples judgement logic from the Mania ruleset's scoring pipeline into a **pluggable strategy registry**. Each HitMode corresponds to an independent note judgement strategy (`IManiaNoteJudgementStrategy`) and hold judgement strategy (`IManiaHoldJudgementStrategy`), with the framework automatically switching between them at runtime based on the player's selected HitMode.

## Differences from Official Lazer

| Aspect | Official Lazer | Ez2Lazer Judgement Framework |
|---|---|---|
| Judgement Logic | Embedded in DrawableManiaNote + JudgementProcessor | **Strategy registry**: IManiaHitModeJudgement → separate Note + Hold strategies |
| HitMode Switching | Requires code changes or ruleset swap | **Runtime hot-switch**, scoring and HUD follow automatically |
| BMS Series | Not supported | BmsHitModeJudgement: 7-tier + empty-judge routing to KPoor |
| O2Jam | Not supported | O2HitModeJudgement + Pill system, combo upgrades to Perfect |
| EZ2AC | Not supported | Ez2AcHitModeJudgement + LN tail softening |
| Malody | Not supported | MalodyHitModeJudgement, independent LN release logic |
| Judgement Priority | Fixed (earliest note first) | Three options: **Smallest delta / Combo priority / Earliest note** |
| Scroll Speed | Fixed speed mode only | Four modes: 40-speed / to default judgement line ms / to real judgement line ms / to bottom ms |

## Supported HitModes

| HitMode | Judgement Tiers | Key Mechanics |
|---|---|---|
| Lazer | Marv→Perf→Great→Good→... | Ez-side replica of official judgement |
| Classic | 1st→2nd→3rd→... | Ez-side replica of official Classic |
| EZ2AC | Kool→Cool→Good→Miss→Fail | LN tail result softened by one tier |
| O2Jam | Cool→Good→Bad→Miss | Pill system: consecutive hits fill pill gauge → upgrade to Perfect |
| LR2 HD | None→P→G→Gd→B→Po→KPo | BMS asymmetric windows + empty-judge routing to KPoor |
| IIDX HD | Same as above | Same, HD judgment windows |
| Raja NM | Same as above | Same, NM judgment windows |
| Malody E | Best→Cool→Good→Miss | Independent LN release judgment |
| Malody B | Same as above | Same, B Judge windows |

## What This Means for Players

- Switching HitMode isn't "just a skin change" — the framework replaces the entire judgement math underneath
- O2Jam's Pill accumulation auto-upgrades judgements to Perfect, making gameplay feel more rewarding
- EZ2AC's LN tail softening prevents long notes from easily dropping to Good — ideal for arcade-style charts
- BMS series empty-judge routing to KPoor matches LR2/IIDX conventions

## Key Concepts for Developers

- **Registry**: `ManiaJudgementRegistry` is the entry point, returning the matching `IManiaHitModeJudgement` for each `EzEnumHitMode`
- **Two-path separation**: `IManiaNoteJudgementStrategy` handles tap/head judgement; `IManiaHoldJudgementStrategy` handles hold tail judgement (including HoldBreak detection)
- **Judgement State**: `ManiaReplayJudgementState` tracks mutable state across input events within a session (e.g., O2's Pill counter)
- **Stage Layout**: `EzStageDefinitionExtensions` manages lane mapping and separators independently from judgement logic

## Related Links

- [Judgement & Health Tables](./HitMode-&-HealthMode-Tables)
- [HitResultScore Tables](./HitResultScore-Tables-English)
- [HUD Widgets - Mania HUD](./HUD-Widgets-English#mania-ruleset-components-ezmaniahud)
