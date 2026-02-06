# Changelog (English)

## Version: 2026-2-6

### Global Settings
- Added HitResult offset correction (mania / non-mania), eliminating hardware latency

### Result Screen
- New HitResult offset correction widget
- Export button to save results as files (for mod transfer)

### Mods
- Reconcile mode: auto pause or rewind based on conditions
- ManiaMod: Clean Column — custom column cleaning, sorting, deletion
- ManiaMod: Nice BPM — adjust speed based on coefficient/BPM
- Ported ManiaMods from KrrTools (KrrLN, N2NC, KrrDP)
- Added RainSpeed mod (speed changes by HP/Acc)

### HUD
- Added Rain pill HP bar HUD widget

### Judgement System
- Rebuilt Poor judgement system, added IIDX/LR2/Raja judgement and HP system

### Song Select
- KeySoundPreview changed to dual-button: blue for preview, yellow for auto-play

### Improvements
- Rebuilt EzPro skin binding callbacks, reduced GC peaks
- Improved performance when mods are enabled
- Code quality adjustments, localization improvements

### Bug Fixes
- Fixed KPC/KPS refresh issue
- Fixed light effect scaling bug
- Fixed HitMode judgement issues
- Fixed bugs in some mods
- Fixed key sound preview switching error

### Maintenance
- Merged latest official updates
- Improved code quality