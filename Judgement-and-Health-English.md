# Judgement and Health (English)

[中文](./判定与血量-中文) | [English](./Judgement-and-Health-English)

## What It Is
Ez2Lazer extends both judgement (HitMode) and health (HealthMode) into switchable rule profiles, progressively aligning with mechanics from multiple rhythm games.

## Implemented Features
- HitMode internals were rewritten for cleaner type/range representation, supporting more complete judgement types and interval displays.
- BMS-style profiles include asymmetric windows and special empty-judgement semantics.
- Ez2Ac, O2Jam, Malody and other modes are continuously refined to align with target mechanics.
- Judgement mode is linked with scoring mode; BMS-style profiles can use EX Score calculation.
- Added judgement-priority options (smallest delta / combo priority / earliest note).

## Mode Mapping Notes
- Since 5-3, switching judgement mode also affects scoring semantics.
- For BMS-style and Ez2Ac-style profiles, classic combo bonus behavior is intentionally not applied by default.
- BMS series uses EX Score approach, see [iidx.org explanation](https://iidx.org/compendium/exscore).
- Ez2Ac reference: [namu.wiki](https://namu.wiki/w/EZ2AC%20%EC%8B%9C%EB%A6%AC%EC%A6%88/%ED%8C%90%EC%A0%95%EA%B3%BC%20%EC%A0%90%EC%88%98%EC%B2%B4%EA%B3%84).
- **EZ2AC LN**: 16th ticks **combo-only** (not basic Kool/Cool counts); **no tail release**; Miss does not break combo, Fail does. Details: [Mania Judgement Framework](./Mania-Judgement-Framework-English#ez2ac-long-notes-7th-20--arcade-aligned).
- Malody reference: [moegirl](https://mzh.moegirl.org.cn/Malody#.E5.88.86.E6.95.B0).
- O2Jam is documented with a simplified ratio in this project context due to complex mechanics; original algorithm reference: [sina](https://games.sina.com.cn/o/z/jyt/2005-01-11/197476.shtml).

## Where to Use
- `Settings -> Judgement Mode / Health Mode`.
- Results and HUD pages display the active judgement categories under the current mode, and changes take effect immediately after modification.

## HitMode/HealthMode Tables
- HitMode/HealthMode reference tables: [Judgement & Health Tables](./HitMode-&-HealthMode-Tables)
- Corresponding judgement score chart, EzHUDHitResultScore table: [HitResultScore Tables](./HitResultScore-Tables-English)

## Notes
- ACC/score/health semantics differ between modes; exercise caution when comparing across modes.
- Some profiles are still being tuned in newer releases; check release notes for changes.
- If sharing score screenshots, please clarify any questions others may have, or specify which Ez2Lazer mode it comes from to avoid misunderstanding that you are cheating.
- Please do not "pretend" to post official scores to mislead others to satisfy vanity.
