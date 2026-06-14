# 脚本皮肤示例：Mania Transformer + BPM 动画

[中文](./SCRIPTED_SKIN_EXAMPLE-ManiaTransformer-中文) | [English](./SCRIPTED_SKIN_EXAMPLE-ManiaTransformer-English)

本页是一份**单文件 `.csx` 示例**：在 Mania Transformer 里挂自定义 HUD 组件，从 `EzResources` 加载帧动画，并按当前谱面 BPM 设置循环速度。

另附两种暂停行为（代码内用注释标明）：

| 组件 | 暂停时动画 |
|------|------------|
| `ManiaEzBpmAnimPauseWithGame` | **随游戏暂停**（继承游玩时钟） |
| `ManiaEzBpmAnimContinueOnPause` | **暂停时仍循环**（独立实时时钟） |

---

## 使用前准备

### 文件放置

```
EzResources/ScriptedSkin/MySkin/
  MySkin.csx                          ← 主皮肤（最小占位即可）
  ManiaMySkinTransformer.csx          ← 本示例（文件名与主脚本 stem 对应）

EzResources/Modify/ExampleBpmAnim/    ← 动画资源（Ez 资源包）
  idle-0.png
  idle-1.png
  idle-2.png
  ...
```

帧命名：基础路径 `Modify/ExampleBpmAnim/idle`，分隔符 `-`，帧号从 `0` 递增（与 `EzResourceStore.GetAnimation` / 下方加载逻辑一致）。

### BPM 帧时长

示例使用与 `EzHUDSpritePlus` 相同口径：

```csharp
// 1/beatDivision 拍 = 一帧时长（毫秒）
double frameMs = DifficultyCalculationUtils.BPMToMilliseconds(bpm, beatDivision: 4);
```

整段动画一轮播完的时间 ≈ `frameMs × 帧数`；`Loop = true` 时持续循环。

---

## 完整示例：`ManiaMySkinTransformer.csx`

以下代码可整段复制到**同一个** `.csx` 文件（含 Transformer + 两个自定义 Drawable）。

```csharp
// ============================================================================
// ManiaMySkinTransformer.csx — Mania Transformer + EzResources BPM 动画示例
// ============================================================================
// 配套主脚本：MySkin.csx（任意最小 Skin 子类 + CreateInfo() 即可）
// 资源路径：EzResources/Modify/ExampleBpmAnim/idle-0.png, idle-1.png, ...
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

// ── Mania Transformer：在 Mania HUD 容器里挂两个对比用组件 ─────────────────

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
                        // 左侧：暂停时动画也停
                        new ManiaEzBpmAnimPauseWithGame(beatmap)
                        {
                            Anchor = Anchor.CentreLeft,
                            Origin = Anchor.Centre,
                            Position = new Vector2(80, -120),
                        },

                        // 右侧：暂停时动画仍按 BPM 循环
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

// ── 共享：从 EzResources 加载帧动画并设置 BPM 帧时长 ─────────────────────────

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

// ── 写法 A：暂停时动画也暂停（跟随游玩时钟）────────────────────────────────

public partial class ManiaEzBpmAnimPauseWithGame : CompositeDrawable
{
    private readonly ManiaBeatmap beatmap;

    [Resolved]
    private EzResourceStore ez { get; set; } = null!;

    // 可选：显式读取游玩暂停状态（默认继承时钟已能暂停，此处演示绑定写法）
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

        // 【暂停时动画也暂停 — 默认行为】
        // 不设置独立 Clock，本 Drawable 继承 Mania HUD 的游玩时钟；
        // 游戏暂停时父级 Time 不再推进，TextureAnimation 的帧进帧自然停止。

        // 【可选：显式绑定 GameplayClockContainer.IsPaused】
        // 与默认行为等价，便于在自定义 Update 逻辑里区分暂停态。
        if (animation != null && gameplayClock != null)
        {
            gameplayClock.IsPaused.BindValueChanged(pause =>
            {
                animation.IsPlaying = !pause.NewValue;
            }, true);
        }
    }
}

// ── 写法 B：暂停时动画仍按 BPM 周期循环 ─────────────────────────────────────

public partial class ManiaEzBpmAnimContinueOnPause : CompositeDrawable
{
    private readonly ManiaBeatmap beatmap;

    [Resolved]
    private EzResourceStore ez { get; set; } = null!;

    // 独立实时时钟：不随游玩暂停而停止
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

        // 【暂停时仍循环 — 关键】
        // 子容器使用 StopwatchClock，与 GameplayClock 解耦；
        // 即使游玩暂停，动画仍按 BPM 帧时长继续 Loop。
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

## 要点速查

| 主题 | 说明 |
|------|------|
| EzResources 加载 | 自定义 `Drawable` 内 `[Resolved] EzResourceStore`，**不要** `if (Resources is EzResourceStore)` |
| BPM 速度 | `DifficultyCalculationUtils.BPMToMilliseconds(bpm, beatDivision)` 作为 `DefaultFrameLength` |
| 暂停同步 | 继承游玩时钟（写法 A）；或 `FramedClock(StopwatchClock)` 子树（写法 B） |
| 挂载位置 | `MainHUDComponents` + `Ruleset != null` 的 `GlobalSkinnableContainerLookup` |

## 相关文档

- [脚本皮肤 API](./SCRIPTED_SKIN_API-中文) — DI、`[Resolved]`、Mania Transformer switch
- [TestScriptedSkin](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin) — 仓库内可运行样板
