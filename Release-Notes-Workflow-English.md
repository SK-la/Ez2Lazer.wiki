# Release Notes Workflow (English)

[中文](./发布说明规范-中文) | [English](./Release-Notes-Workflow-English)

This workflow is designed for Ez2Lazer's commit-first release style (few merges, mostly direct commits).

## Goals
- Reduce manual release-writing effort.
- Keep Releases, Wiki and README consistent.
- Transform raw commit history into user-friendly feature sections.

## Recommended Flow
1. Define scope: previous tag to current tag (or commit).
2. Run the script to generate a categorized draft.
3. Curate manually: merge duplicates, rewrite wording, add caveats.
4. Sync affected Wiki sections.
5. Publish the curated text in GitHub Releases.

## Script
- Path: `osu/GenerateReleaseNotes.ps1`
- Example:

```powershell
pwsh ./GenerateReleaseNotes.ps1 -FromRef "2026-5-1" -ToRef "2026-5-6" -Output "../release-2026-5-6.md" -Title "Release 2026-5-6"
```

## Category Mapping
- Song Select
- Game Settings
- Skin
- Mod
- HUD/Results
- Editor
- Judgement and Health
- Audio
- Stability and Performance

## Maintenance Rule
- For each release, update:
  - [Feature Overview](./Feature-Overview-English)
  - Relevant module pages (for example [Song Select](./Song-Select-English))
- README should remain a stable index page, not a full changelog.
