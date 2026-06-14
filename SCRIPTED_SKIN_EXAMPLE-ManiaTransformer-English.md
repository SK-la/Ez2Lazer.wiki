# Scripted Skin Example: Mania Transformer + BPM Animation

[中文](./SCRIPTED_SKIN_EXAMPLE-ManiaTransformer-中文) | [English](./SCRIPTED_SKIN_EXAMPLE-ManiaTransformer-English)

This page is a **single-file `.csx` example**: attach custom HUD drawables from a Mania Transformer, load frame animation from `EzResources`, and set loop speed from the current beatmap BPM.

Two pause behaviours are included (marked with comments in code):

| Component | When game is paused |
|-----------|---------------------|
| `ManiaEzBpmAnimPauseWithGame` | **Animation pauses** (gameplay clock) |
| `ManiaEzBpmAnimContinueOnPause` | **Animation keeps looping** (real-time clock) |

---

## Setup

### File layout

```
EzResources/ScriptedSkin/MySkin/
  MySkin.csx
  ManiaMySkinTransformer.csx

EzResources/Modify/ExampleBpmAnim/
  idle-0.png
  idle-1.png
  idle-2.png
  ...
```

Base path `Modify/ExampleBpmAnim/idle`, `-` separator, frames from `0` upward.

### BPM frame length

Same as `EzHUDSpritePlus`:

```csharp
double frameMs = DifficultyCalculationUtils.BPMToMilliseconds(bpm, beatDivision: 4);
```

One loop duration ≈ `frameMs × frameCount` with `Loop = true`.

---

## Full example: `ManiaMySkinTransformer.csx`

Copy the entire block into **one** `.csx` file (Transformer + both drawables).

```csharp
// ============================================================================
// ManiaMySkinTransformer.csx — Mania Transformer + EzResources BPM animation
// ============================================================================

using System;
using osu.Framework.Allocation;
using osu.Framework.Graphics;
using osu.Framework.Graphics.Animations;
using osu.Framework.Graphics.Containers;
using osu.Framework.Timing;
using osu.Game.Beatmaps;
using osu.Game.EzOsuGame;
using osu.Game.Rulesets.Difficulty.Utils;
using osu.Game.Rulesets.Mania.Beatmaps;
using osu.Game.Screens.Play;
using osu.Game.Skinning;
using osuTK;

public class ManiaMySkinTransformer : SkinTransformer
{
    private readonly ManiaBeatmap beatmap;

    public ManiaMySkinTransformer(ISkin skin, IBeatmap beatmap)
        : base(skin)
    {
        this.beatmap = (ManiaBeatmap)beatmap;
    }

    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
    {
        switch (lookup)
        {
            case GlobalSkinnableContainerLookup containerLookup
                when containerLookup.Lookup == GlobalSkinnableContainers.MainHUDComponents
                     && containerLookup.Ruleset != null:
                return new DefaultSkinComponentsContainer(_ => { })
                {
                    Children = new Drawable[]
                    {
                        new ManiaEzBpmAnimPauseWithGame(beatmap)
                        {
                            Anchor = Anchor.CentreLeft,
                            Origin = Anchor.Centre,
                            Position = new Vector2(80, -120),
                        },
                        new ManiaEzBpmAnimContinueOnPause(beatmap)
                        {
                            Anchor = Anchor.CentreRight,
                            Origin = Anchor.Centre,
                            Position = new Vector2(-80, -120),
                        },
                    },
                };
        }

        return base.GetDrawableComponent(lookup);
    }
}

static class ManiaEzBpmAnimLoader
{
    public const string ANIM_BASE_PATH = "Modify/ExampleBpmAnim/idle";

    public static TextureAnimation? TryLoad(EzResourceStore ez, double frameLengthMs)
    {
        var animation = new TextureAnimation(startAtCurrentTime: true)
        {
            Loop = true,
            DefaultFrameLength = frameLengthMs,
            Anchor = Anchor.Centre,
            Origin = Anchor.Centre,
        };

        for (int i = 0; i < 240; i++)
        {
            var texture = ez.Get($"{ANIM_BASE_PATH}-{i}");
            if (texture == null)
                break;

            animation.AddFrame(texture);
        }

        return animation.FrameCount > 0 ? animation : null;
    }

    public static double GetBpmFrameLength(ManiaBeatmap beatmap, int beatDivision = 4)
    {
        double bpm = beatmap.BeatmapInfo.BPM;
        if (bpm <= 0)
            return 1000.0 / 60.0;

        return DifficultyCalculationUtils.BPMToMilliseconds(bpm, beatDivision);
    }
}

// ── Option A: animation pauses with game ────────────────────────────────────

public partial class ManiaEzBpmAnimPauseWithGame : CompositeDrawable
{
    private readonly ManiaBeatmap beatmap;

    [Resolved]
    private EzResourceStore ez { get; set; } = null!;

    [Resolved(canBeNull: true)]
    private GameplayClockContainer? gameplayClock { get; set; }

    private TextureAnimation? animation;

    public ManiaEzBpmAnimPauseWithGame(ManiaBeatmap beatmap)
    {
        this.beatmap = beatmap;
        AutoSizeAxes = Axes.Both;
    }

    [BackgroundDependencyLoader]
    private void load()
    {
        double frameMs = ManiaEzBpmAnimLoader.GetBpmFrameLength(beatmap);
        animation = ManiaEzBpmAnimLoader.TryLoad(ez, frameMs);

        if (animation != null)
            AddInternal(animation);
    }

    protected override void LoadComplete()
    {
        base.LoadComplete();

        // [Pause with game — default]
        // No independent Clock; inherits gameplay clock from Mania HUD tree.
        // When the game pauses, Time stops and TextureAnimation stops advancing.

        // [Optional: explicit IsPaused bind]
        if (animation != null && gameplayClock != null)
        {
            gameplayClock.IsPaused.BindValueChanged(pause =>
            {
                animation.IsPlaying = !pause.NewValue;
            }, true);
        }
    }
}

// ── Option B: animation keeps looping while game is paused ──────────────────

public partial class ManiaEzBpmAnimContinueOnPause : CompositeDrawable
{
    private readonly ManiaBeatmap beatmap;

    [Resolved]
    private EzResourceStore ez { get; set; } = null!;

    private readonly StopwatchClock realTimeClock = new StopwatchClock(true);

    public ManiaEzBpmAnimContinueOnPause(ManiaBeatmap beatmap)
    {
        this.beatmap = beatmap;
        AutoSizeAxes = Axes.Both;
    }

    [BackgroundDependencyLoader]
    private void load()
    {
        double frameMs = ManiaEzBpmAnimLoader.GetBpmFrameLength(beatmap);
        var animation = ManiaEzBpmAnimLoader.TryLoad(ez, frameMs);

        if (animation == null)
            return;

        // [Keep looping on pause — key]
        // Child container uses StopwatchClock, decoupled from GameplayClock.
        AddInternal(new Container
        {
            AutoSizeAxes = Axes.Both,
            Clock = new FramedClock(realTimeClock),
            Child = animation,
        });
    }
}
```

---

## Quick reference

| Topic | Notes |
|-------|-------|
| EzResources | `[Resolved] EzResourceStore` inside `Drawable`; do not cast constructor `resources` |
| BPM speed | `DefaultFrameLength = BPMToMilliseconds(bpm, beatDivision)` |
| Pause sync | Inherit gameplay clock (A) or `FramedClock(StopwatchClock)` subtree (B) |
| Mount point | `MainHUDComponents` with `Ruleset != null` |

## See also

- [Scripted Skin API](./SCRIPTED_SKIN_API-English)
- [TestScriptedSkin](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin)
