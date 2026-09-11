# Mania Skills System (English)

[中文](./Mania-技能系统-中文) | [English](./Mania-Skills-System-English)

## What this is

A **local osu!mania skill profile**: Mina/Etterna-style SSR, chart structure info (CSI), and dan evidence bucketing, shown in song select, HUD, and Local Profile.

Bucketing aligns with [mania-hub](https://mania-tracker.com) player-skills, but everything is computed and stored on-device (no online leaderboard dependency).

> **Easy to confuse**: this is **not** xxy star rating (🌙) and **not** official Star Rating. On the HUD radar, **Xxy / PS** are chart-analysis modes; **Skill** is this system’s player SSR / pattern axes.

## Where players see it

| Surface | What you get |
|---------|----------------|
| Song select **Ez analysis wedge** | **DualPanel** (RC \| LN dan + skillset tiles) + radar **Skill** mode |
| HUD **EzHUDRadarPanel** | Modes include Metadata / Key Pattern / Xxy / **Skill** |
| HUD / wedge **EzHUDDanDualPanel** | RC and LN sides: headline dan + jack/tech/speed/… tiles |
| Song select **ChartDan chip** | Nomod ChartDan for the current chart (read-only) |
| **Local Profile → Track → Skills** | Keymode chips, Skills radar, DualPanel, SSR bars, Clear list |

Song select emphasizes “this chart’s ChartDan + your skillsets”. Local Profile emphasizes the full recomputed player portrait.

## Core concepts

### SSR (player skill)

- Each score → Mina vector → aggregated player SSR.
- **4K Skill radar**: Stream / Jumpstream / Handstream / Stamina / Jack / Chordjack / Tech axes (display gate roughly `value ≥ 1`).
- **6/7/8K Skill radar**: mostly **pattern ratings** (Overall SSR × chart CSI patterns); axis count can vary by keymode — expected.

### CSI (Chart Skill Info)

- Chart structure tags/clusters (patterns, JackDemand, LeoBlack clusters, …).
- Decides which clears file into DualPanel jack / tech / speed / … tiles.
- **Not** xxy star rating.

### ChartDan

- Chart dan estimate: prefer **xxySR → Sunny table**, else MSD Overall; family/MSD metadata may still come from MSD.
- Song-select hot path is **Realm read-only** — no Mina on every chart switch.

### DualPanel skillset tiles

| Keymode × side | Tiles |
|----------------|-------|
| **4K RC** | jack / tech / speed / stamina |
| **6/7/8K RC** | jack / tech / speed / stream |
| **7K LN** | lngeneral / lntech / lninverse / lnrelease |
| **4K / 6K LN** | **no** skillset tiles (side headline only) |

Filing rules (hub-aligned, summary):

- **4K jack**: play SSR top ∈ {JackSpeed, Chordjack}, or CSI `chordjack` / `speedjack`, or `JackDemand`.
- **4K tech / speed / stamina**: Mina argmax (with stamina / handstream special cases).
- **6/7K speed**: CSI tag **`delay` only** (score gate 0.25).
- **6/7K jack / tech / stream**: CSI tags (plus clusters when present).

### Clear quorum (why a tile is empty)

A tile stays dark if its **primary** filed clear count is **&lt; 4** (`CLEAR_QUORUM`). That is a **legal empty**, not a wiring bug.

Common cases: 4K jack and 6/7K speed (too few delay clears).

Side headlines also use a clear window (`CLEAR_WINDOW = 20`) and skillset fold rules.

## 4K vs 6/7/8K

| | 4K | 6/7/8K |
|--|----|--------|
| Skill radar | Mina SSR axes | Pattern axes `player_pattern.*` (variable count) |
| DualPanel speed | Mina Stream-related bucket | **`delay` tag** |
| DualPanel jack | Mina jack axes / tags / JackDemand | CSI jack, etc. |

## Where data lives

See [Ez Client Realm architecture](./EzClientRealm-架构-中文) (中文). Summary:

| Data | Store |
|------|--------|
| CSI / ChartDan / player SSR·pattern / dan skillset cache | **`client.realm`** (Ez v8–v10) |
| Per-play axis evidence, dan clear evidence | **`ez-local-profile.sqlite`** |
| Baseline xxy / Tag / baseline PP | Realm `BeatmapInfo` (ChartDan may read xxy) |
| KPS / column stats | `ez-analysis_*.sqlite` (**not** Skills) |

UI reads **only via `EzSkillProvider`**. Song-select DualPanel chart side is **read-only**; player skillsets are **written** during Local Profile recompute.

## How to recompute

1. Open **Settings → Experimental / Local Profile** and run Skills / Local Profile **recompute** for a username (`ComputeAsync`).
2. Pipeline: score aggregation → SSR / axis evidence → dan clears → `RefreshDanSkillsets`.
3. After a CSI InfoVersion bump, **recompute again** so DualPanel picks up new tags.
4. ChartDan may be filled by background analysis / MSD jobs; the chart side can stay empty until then.

Song select has **no** recompute button — it only shows existing results.

## FAQ

**A tile stays empty forever?**  
Check whether that skillset has ≥ 4 primary clears. Under-quorum empties are expected.

**Skill radar vs Xxy mode?**  
Different systems. Xxy / Bracket / PS describe chart difficulty structure; Skill shows player SSR / pattern skill.

**Relation to Local Account?**  
None. [Local Account](./Local-Account-English) is offline login; Local Profile Skills is score-skill recompute and display.

**Relation to BMS / branch xxy filters?**  
None. Those use analysis / branch sqlite xxy paths — see [Song Select](./Song-Select-English) and the Realm architecture page.

## Related

- [Ez Client Realm architecture](./EzClientRealm-架构-中文) (中文)
- [Song Select](./Song-Select-English)
- [HUD Widgets](./HUD-Widgets-English)
- [Experimental Features](./Experimental-Features-English)
- [FAQ](./FAQ)

## Maintainer pointers (short)

Code under `osu.Game/EzOsuGame/Skills/`: `EzSkillProvider`, `EzSkillStore`, `EzPlayerSsrAggregator`, `EzPlayerDanAggregator`, `EzDanSkillsetFiling`, `EzChartDanEstimator`, `EzChartSkillInfo*`.  
UI: `EzHUDDanDualPanel`, `EzHUDRadarPanel`, `BeatmapEzAnalysisWedge`, `EzLocalProfileTrackSkillsBody`.  
In-repo diagnostics (not player docs): `artifacts/skills-evidence-map.md`.
