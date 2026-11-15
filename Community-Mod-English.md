# Community Mod (English)

[中文](./Community-Mod-中文) | [English](./Community-Mod-English)

## Introduction
CommunityMod is a collection of extension mods contributed by the community. These mods are submitted and maintained by the developer community, continuously adding new features.

## Contributor (YuLiangSSS/HeavenUsurper) Mod
The following mods were developed by [YuLiangSSS](https://github.com/YuLiangSSS)([osu! Profile](https://osu.ppy.sh/users/15889644)), with algorithm optimization and code refactoring by me.
Since the files were not submitted through PR, his commit records are not on git, so the original author is noted here.

### Judgments Adjust
Custom judgement system mod
- Supports custom hit windows for Perfect/Great/Good/Ok/Meh/Miss (precision 0.1ms)
- Supports custom score ratios for each judgement level
- Supports independent enable/disable for hit windows and score ratio functions

### LN Judgement Adjust
Long note judgement adjustment mod
- Supports independent control of long note body judgement toggle
- Supports independent control of long note tail judgement toggle
- Supports multiple judgement combination modes to optimize audio-visual sync experience

### NtoM - Nk to Mk Converter
Key count conversion mod
- Supports conversion between different key counts
- Each added column is cleaned with NoteCleanup. Overlapping notes are no longer moved to another column
- 1/8 beats only relax long-note heads. Taps and column changes are still removed at 1/4, so adding keys does not double the density

### TI - True Inverse
- Welds taps into long notes and turns long notes into gaps
- Minimum hold length, tail gap, and minijack avoidance, in beats or milliseconds
- A long note shorter than the minimum hold length is treated as a tap

### NtMA - Nk to Mk Converter Another
Enhanced key count conversion mod
- Supports smarter note distribution algorithms
- Supports special handling for long notes

> **Cleaner (formerly CL/MC) has been removed.** Use LA Mod **NC - NoteCleanup** for beatmap note cleaning.

### EXT - Extend Keys
Mania extended key-count mod (community contribution @zzzzv)
- Extends visible/playable columns without rewriting chart semantics
- When stacking with key-conversion mods, check **processing order** first

### NJ - New Judgement
New judgement system mod
- Supports BPM-based dynamic judgement windows
- Supports custom judgement split parameters

### NA - Note Adjust
Note adjustment mod
- Supports seed-controlled randomization
- Supports adjusting note density and distribution patterns

### HealthAdaptive
Health adaptive mod
- Supports dynamic health system adjustment based on player performance
- Supports automatic difficulty balancing

### AccuracyAdaptive
Accuracy adaptive mod
- Supports real-time accuracy monitoring
- Supports dynamic adjustment of judgement or speed

### DP - DoublePlay
Double play mode mod
- Supports split-screen or zone display
- Supports independent judgement and scoring systems

### DS - DoubleSpace
Double space mod
- Supports changing note arrangement patterns
- Supports providing different rhythm challenges

### Gracer
Grace judgement optimization mod
- Supports optimizing Grace judgement logic
- Supports improving judgement accuracy

### LNTransformer
Long note transformation mod
- Supports multiple transformation modes
- Supports configurable transformation parameters

### DD - LN Double Distribution
Long note double distribution mod
- Supports seed-based random distribution
- Supports maintaining overall chart structure

### LSA - LN Long Short Addition
Long note long-short addition mod
- Supports intelligent generation of long and short notes
- Supports coordination with original chart rhythm

### LNS - LN Simplify
Long note simplification mod
- Supports reducing long note complexity
- Suitable for beginner practice

### RA - Release Adjust
Release judgement adjustment mod
- Supports adjusting release time window
- Supports improving long note tail judgement experience

### RY - Remedy
Fix mod
- Supports automatic detection and fixing of issues
- Supports manual configuration of fix rules

### PT - PlayfieldTransformation
Playfield transformation mod
- Supports multiple transformation effects
- Supports configurable transformation parameters

## Contributor (krrcream) Mod
The following mods were developed by [krrcream](https://github.com/krrcream)([osu! Profile](https://osu.ppy.sh/users/14769563)), with algorithm optimization and code refactoring by me.

### KrrRandomPlus: Random Enhancement Mod
- BMS-style random enhancement
- Supports smarter chart transformation

