# Experimental Features (English)

[中文](./试验功能-中文) | [English](./Experimental-Features-English)

## What is this

Experimental features are new capabilities in Ez2Lazer that are currently being tested. They may be unstable or adjusted in future versions.

## Current Experimental Features

### Judgement Clock Sub-frame Compensation

Provides more precise judgement timing, reducing judgement errors caused by frame rate fluctuations.

### Latency Survey Tracking

Helps developers and advanced users track and analyze audio/input latency issues for optimizing gameplay experience.

### Camera HUD

**Enable Camera HUD** is off by default. While off, the capture backend is not loaded and frame rate is unaffected. **EzHUDCamera** in a skin enumerates devices and shows a picture only after it is on. See [HUD Widgets](./HUD-Widgets-English).

### Game Clock Investigation

Provides detailed monitoring of the internal game clock for diagnosing performance issues and synchronization anomalies.

### GC type (Server / Workstation)

Location: `Settings -> Experimental`.

- **Server GC** (default): multi-heap, background collection; shorter main-thread pauses under heavy allocation, higher memory use.
- **Workstation GC**: single heap, lower memory, but more frequent gen0/gen1 pauses on the main thread.
- Requires a **game restart**; the desktop `runtimeconfig` default remains Server; Ez applies your choice early at process start.

### Local Profile / Mania Skills recompute

Experimental settings can trigger Local Profile Skills **recompute** (`ComputeAsync`): aggregate scores → SSR / clear evidence → DualPanel skillsets.

Song-select DualPanel and radar Skill mode are read-only; recompute starts here. See [Mania Skills System](./Mania-Skills-System-English).

### Audio Driver Latency Check

Choose **Run audio driver latency check** in Experimental Features. The test screen lets you select an audio device and trigger a built-in sample to validate input-to-playback timing through the active output driver. Leaving the screen restores the previous device. Measurement ends at the PCM threshold in the output path and does not include the time until sound reaches the speakers.

## How to Enable

These features are disabled by default and need to be manually enabled in the advanced options of settings.

## Notes

- Experimental features may affect game stability
- Not recommended for official competitions or score recording
- Features may be adjusted or removed in subsequent versions
