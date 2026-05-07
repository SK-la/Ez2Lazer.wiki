# Judgement and Health (English)

[中文](./判定与血量-中文) | [English](./Judgement-and-Health-English)

## What It Is
Ez2Lazer extends both judgement (HitMode) and health (HealthMode) into switchable rule profiles.

## Implemented Features
- HitMode internals were rewritten for cleaner type/range representation.
- BMS-style profiles include asymmetric windows and special empty-judgement semantics.
- Ez2Ac, O2Jam and Malody-aligned behavior is continuously refined.
- Scoring logic now follows selected judgement profile (for example EX Score style in BMS flows).
- Added judgement-priority modes (smallest delta / combo priority / earliest note).

## Where to Use
- `Settings -> Judgement Mode / Health Mode`.
- Results/HUD views show mode-valid judgement categories.

## Notes
- ACC/score/health semantics differ between modes; do not compare directly across modes.
- Some profiles are still being tuned in newer releases.
