# Mania Skills System (English)

[中文](./Mania-技能系统-中文) | [English](./Mania-Skills-System-English)

## What this is

A **local osu!mania skill tree**: from scores you have played, estimate which key-pattern strengths and roughly which dan band you sit in — shown in song select, HUD, and Local Profile.

The approach aligns with [mania-hub](https://mania-tracker.com) player-skills, but everything is computed and stored on-device with **no online data**. Recent builds persist more of the player skill summary in **Realm (Ez v12)** and use **A/B/C/D domain names** for Mina skill axes where helpful.

> **Easy to confuse**: among HUD radar data sources, **XxySR / PS** describe chart difficulty structure (Ez-side). Switch to **Skill** for this system’s player skill.
>
> The Skill radar defaults to comparing **Player** (green) and **Beatmap** (yellow) vectors. The data source is **MSD**.

## Where players see it

| Surface | What you get |
|---------|----------------|
| Song select **Ez analysis** | Radar + dan DualPanel (both also available as HUD widgets). In the dropdown, switch the data source to **Skill**, and pick a **Player** name to track. |
| HUD / **EzRadar** | Modes include Metadata / Key Pattern / Xxy / **Skill** |
| HUD / **DualPanel** | RC and LN sides: headline dan + jack/tech/speed/… tiles |
| Beatmap card **ChartDan** chip | Nomod chart-dan estimate (read-only), key-pattern tag, rating |
| **Local Profile → Track → Skills** | Keymode chips, Skills radar, DualPanel, SSR bars, Clear list |

Song select emphasizes “this chart’s dan + your matching skillsets”. Local Profile emphasizes the full recomputed player portrait.

## Chart Analysis Axes

- Sunny SR4 persists six chart skill axes and shows them on the song-select skill panel. Skill stars follow the active analysis system. Column counts appear in the summary, while star ratings appear in the rating panel.
- **KeyPattern (EKP)** is a separate chart-analysis system. Its five axes are quantized from Sunny stars and read Sunny star ratings and PP. Pattern slots are independent of player skill tags.
- Song-select skill-axis sorting and grouping follow the radar on the right side of the wedge. Inventory analysis axes also have a radar view, and batch analysis runs in the background.
- ChartDan uses chart object counts to decide when to store and display an LN dan. The LN ratio is the hold count divided by the total object count.

### UI screenshots

![Song select: Ez analysis wedge](./images/Wedge-EzAnalysis.png)
![Song select: Panel Skill](./images/Panel-Skill.png)

*Fig. 1 · Song-select wedge: DualPanel, ChartDan chip, Skill radar entry*

![HUD: radar Skill mode](./images/EzHUDRadarPanel-Skill.png)

*Fig. 2 · In-game HUD: radar on Skill (player vs beatmap vectors)*

![Local Profile entry](./images/LocalProfile-Entry.png)
![Local Profile → Track → Skills](./images/LocalProfile-TrackScreen.png)

*Fig. 3 · Local Profile: entry, then Track → Skills (keymode chips, radar, DualPanel, SSR, Clear list)*

![Settings: Skills recompute](./images/SkillsCompute-SettingsEntry.png)

*Fig. 4 · Settings: player Skills recompute, and Realm MSD / CSI / ChartDan maintenance targets*

## Terms and abbreviations

Everything below uses these words. Skim once; you do not need every detail on first read.

| Term / abbr | Plain meaning |
|-------------|---------------|
| **SSR** (Skillset Rating) | **Player** strength on each pattern axis. Each score becomes a vector, then aggregates into your portrait. Mina / Etterna tradition. |
| **Overall** | The “total difficulty” axis inside an SSR / MSD vector — not a separate system. ChartDan may fall back to MSD Overall when xxy is missing. |
| **MSD** (Mina Skill Difficulty) | **Chart-side** Mina difficulty vector (pattern axes + Overall, …). Computed in the background into Realm; used by ChartDan and some 6/7/8K pattern ratings. Also the Skill radar’s beatmap vector source. |
| **CSI** (Chart Skill Info) | **Chart structure info**: tags/clusters such as jack / delay / tech. Decides which DualPanel tile a clear files into. **Not** xxy star rating. |
| **ChartDan** | **Chart dan estimate** (roughly which dan band this chart is). Prefers baseline **xxySR → Sunny tables**; otherwise MSD Overall. Song-select hot path only reads cached results. |
| **DualPanel** | The **two-sided dan panel** on song select / HUD: RC vs LN; side headline is dan, tiles are skill directions (skillsets). |
| **skillset / tile** | A DualPanel cell such as jack, tech, speed, stamina, stream, or 7K LN lngeneral, …. Where clear evidence is filed. |
| **Bucketing / filing** | Rules that assign one clear to one skillset tile. Hub-aligned; players need not memorize the implementation. |
| **Clear** | A pass that counts as evidence (for side headlines and tiles). |
| **Clear quorum** | A tile only **lights up** when that direction has at least **4** primary filed clears. Under 4 → empty is expected, not a UI bug. |
| **RC / LN** | Regular Clear vs Long Note sides on DualPanel. |
| **Mina / Etterna** | The difficulty / skill tradition this SSR and MSD follow (MinaCalc, etc.). |
| **xxy / xxySR / 🌙** | A separate chart star-rating analysis (radar Xxy mode). ChartDan **may read** baseline xxy; the Skill radar itself is not xxy. |
| **Local Profile** | On-device player archive; **Track → Skills** shows the full portrait. Player SSR / DualPanel **writes** happen on recompute here — not a song-select button. |
| **BDSP** | Background jobs that backfill missing MSD, CSI, ChartDan, …. Players only need “missing data fills in over time”; the acronym is optional. |

### DualPanel tiles by keymode

| Keymode × side | Tiles |
|----------------|-------|
| **4K RC** | jack / tech / speed / stamina |
| **6/7/8K RC** | jack / tech / speed / stream |
| **7K LN** | lngeneral / lntech / lninverse / lnrelease |
| **4K / 6K LN** | **no** skillset tiles (side headline only) |

### 4K vs 6/7/8K at a glance

| | 4K | 6/7/8K |
|--|----|--------|
| Skill radar | Mina player SSR axes | Mostly pattern ratings (overall SSR × chart CSI patterns); axis count can vary by keymode — expected |
| DualPanel speed | Stream-related Mina results | Mostly CSI **delay**-tagged clears |
| DualPanel jack | Mina jack axes / tags | CSI jack-like tags, etc. |

Empty forever? Check whether that direction has ≥ 4 clears. Common empties: 4K jack, 6/7K speed (few delay clears).

## Where data lives, and which rebuild updates it

File-level detail: [Ez Client Realm architecture](./EzClientRealm-架构-中文) (中文). Here: **which settings action touches which Skills piece.**

### Two entrances (do not mix them)

| Entrance | Rough path | Owns |
|----------|------------|------|
| **Local Profile / Skills recompute** | Settings → Experimental (or Local Profile) → pick username → recompute | **Player side**: score aggregation → SSR → clear evidence → DualPanel tiles. Song select has **no** this button. |
| **Data maintenance** | Settings → Ez → **Data maintenance** (pick target → run; backfill missing or force full) | **Chart-side caches** and other analysis stores: MSD, CSI, ChartDan, xxy, Tag, KPS, … |

On startup the background also **auto-backfills missing** Realm items (MSD / CSI / ChartDan, …). “Force full recalculation” in data maintenance clears then recomputes — useful after version bumps or obviously wrong results.

**LN chart min hold objects** (`Settings -> Ez -> Ez Skill`, default **150**, range 0–1000) is the absolute ChartDan LN-half gate: hold count above it counts as LN even when the hold ratio is under the ratio line (45%, or 37.5% on 7K). Saved ChartDan is not rewritten until **Data maintenance → Realm chart skill chain** is run.

### Skills-related: data ↔ maintenance target

| What you care about | Main store | Matching recompute |
|---------------------|------------|--------------------|
| Chart MSD vector (axes, Overall) | `client.realm` | Data maintenance → **Realm MSD**; startup also backfills gaps |
| Chart structure CSI | `client.realm` | Data maintenance → **Realm ChartSkillInfo** (usually after MSD) |
| Chart ChartDan | `client.realm` | Data maintenance → **Realm ChartDan**; may also write when MSD succeeds. Needs usable xxy or MSD |
| Player SSR, pattern ratings, DualPanel tiles | Summary in `client.realm`; per-play axis / clear evidence in **`ez-local-profile.sqlite`** | **Only** Local Profile / Skills **recompute** (not the Realm MSD dropdown) |
| Baseline xxy (🌙; ChartDan prefers it) | `client.realm` beatmap fields | Data maintenance → **Realm Xxy SR** |
| Video / storyboard Tag, etc. | `client.realm` | Data maintenance → **Realm Tag** (not Skills) |
| Baseline PP | `client.realm` | Data maintenance → **Realm PP** (not Skills) |
| KPS / column stats (song-select graphs, …) | `ez-analysis_*.sqlite` | Data maintenance → **SQLite main kps/KPC** (**not** Skills) |
| Branch library precomputed xxy/PP | branch sqlite | Data maintenance → **SQLite songs branches xxy/PP** (**not** Skills) |

> After a CSI algorithm version bump: chart CSI updates via background / **Realm ChartSkillInfo**; player DualPanel only picks up new tags after another **Local Profile recompute**.

### Read vs write (player-facing)

- Song-select DualPanel, Skill radar, ChartDan chip: **read-only** cached results.
- Chart side (MSD / CSI / ChartDan) empty: wait for background backfill, or run the matching data-maintenance target.
- Player tiles / radar empty or stale: run **Local Profile recompute**; rebuilding MSD alone **does not** refresh your SSR portrait.

## FAQ

**A tile stays empty forever?**  
Check whether that skillset has ≥ 4 primary clears. Under-quorum empties are expected.

**Skill radar vs Xxy mode?**  
Different systems. Xxy / Bracket / PS describe chart difficulty structure; Skill shows player SSR / pattern skill (and the beatmap MSD overlay on the same radar).

**Relation to Local Account?**  
None. [Local Account](./Local-Account-English) is offline login; Local Profile Skills is score-skill recompute and display.

**Relation to BMS / branch xxy filters?**  
None. Those use analysis / branch sqlite xxy paths — see [Song Select](./Song-Select-English) and the Realm architecture page.

**If I edit an empty chart and save, will MSD / dan update?**  
Yes, keyed by **beatmap content hash**. Content change ⇒ new hash ⇒ treated as missing and recomputed; unchanged content will not keep failing as perpetual missing once settled.

## Related

- [Ez Client Realm architecture](./EzClientRealm-架构-中文) (中文)
- [Song Select](./Song-Select-English)
- [HUD Widgets](./HUD-Widgets-English)
- [Experimental Features](./Experimental-Features-English)
- [FAQ](./FAQ)

## Maintainer pointers (short)

Code under `osu.Game/EzOsuGame/Skills/`: `EzSkillProvider`, `EzSkillStore`, `EzPlayerSsrAggregator`, `EzPlayerDanAggregator`, `EzDanSkillsetFiling`, `EzChartDanEstimator`, `EzChartSkillInfo*`.  
UI: `EzHUDDanDualPanel`, `EzHUDRadarPanel`, `BeatmapEzAnalysisWedge`, `EzLocalProfileTrackSkillsBody`.  
Maintenance enum: `EzDataRebuildTarget` (`RealmMsd` / `RealmChartSkillInfo` / `RealmChartDan`, …).  
In-repo diagnostics (not player docs): `artifacts/skills-evidence-map.md`.
