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

## Scoring Mapping Notes (migrated from legacy page)
- Since 2026-05-03, judgement profile switches also affect scoring semantics.
- For BMS-style and Ez2Ac-style profiles, classic combo bonus behavior is intentionally reduced/ignored.
- BMS EX-style reference: [iidx.org](https://iidx.org/compendium/exscore).
- Ez2Ac reference: [namu.wiki](https://namu.wiki/w/EZ2AC%20%EC%8B%9C%EB%A6%AC%EC%A6%88/%ED%8C%90%EC%A0%95%EA%B3%BC%20%EC%A0%90%EC%88%98%EC%B2%B4%EA%B3%84).
- Malody reference: [moegirl](https://mzh.moegirl.org.cn/Malody#.E5.88.86.E6.95.B0).
- O2Jam is documented with a simplified ratio in this project context; original algorithm reference: [sina](https://games.sina.com.cn/o/z/jyt/2005-01-11/197476.shtml).

## Where to Use
- `Settings -> Judgement Mode / Health Mode`.
- Results/HUD views show mode-valid judgement categories.

## Detailed Tables (Legacy)
- Original detailed timing/health tables are preserved here: [Judgement-&-Health (Legacy)](./Judgement-&-Health).
- Recommended usage: this page for concepts, legacy page for exact numeric windows.

## Notes
- ACC/score/health semantics differ between modes; do not compare directly across modes.
- Some profiles are still being tuned in newer releases.
