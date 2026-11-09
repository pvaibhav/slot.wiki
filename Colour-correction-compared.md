In October 2026 we compared slot's colour correction with the colour presets in the [RetroGame66 fork of slot](https://github.com/RetroGame66/slot/tree/5b146a33339cc615358f8a5824557fc7e0d6d5fb) (branch `66-mods`, commit `5b146a3`).

## What each one does

Slot's Colour Correction setting asks the emulator core to correct colours. For GBA games, mGBA and gpSP use the same formula: input gamma 3.2, output gamma 2.2, a brightness of 0.94, and this colour matrix:

```
0.820  0.240 -0.060
0.125  0.665  0.210
0.195  0.075  0.730
```

This is the same arithmetic as RetroArch's `gba-color` shader. We checked every one of the 32,768 GBA colours, and gpSP's table matches mGBA's formula exactly. It also darkens midtones: a middle grey of 128 comes out near 90.

The RetroGame66 fork adds a shader after the emulator with 18 colour grades for GBA and GBC. Five are colour matrices, named AGB-001, libretro GBA, VBA, GBC transpose and NDS. The rest are grayscale, duotones, palette mappings and photographic looks. You can also pick one of seven LCD masks.

The AGB-001 grade is hand-tuned. Its source calls the values a first pass to tune to taste, so the name doesn't mean it was measured from a real AGB-001 screen. It doesn't model room light, the reflective panel or the LCD's slow response.

## How close they are

None of the fork's grades matches slot's correction. The closest is libretro GBA, with an average difference of 18.2 out of 255 per colour channel across all GBA colours. AGB-001 differs by 25.7. libretro GBA uses different matrix values and gamma 2.2 on both sides, so it skips the core's midtone darkening.

![Slot's core correction next to the fork's grades](images/deorem-slot-core-comparison.png)

![The fork's six hardware-style grades, mask off](images/deorem-hardware-flat.png)

![The AGB-001 grade with each of the seven LCD masks](images/deorem-agb001-masks.png)

The sheets apply each colour transform to a published screenshot of Metroid: Zero Mission. We checked every pixel of our renders against the fork's own shader running in WebGL 2, and none differed. They leave out the RG SP's panel calibration, so they don't predict how a real GBA looks under any particular light.

Since then this fork added the Authentic shader, which models each console's reflective screen from measurements. See the [README](https://github.com/pvaibhav/slot#readme).

## Sources

- [mGBA colour correction at the pinned commit](https://github.com/libretro/mgba/blob/e31759b24e7a4e3899285ff720d7b573ac328ae7/src/platform/libretro/libretro.c#L321)
- [gpSP colour table generator](https://github.com/libretro/gpsp/blob/7b2dd37394e2822110cacef321e9bb291a305b77/tools/generate_cc_lut.c)
- [RetroArch gba-color shader](https://github.com/libretro/glsl-shaders/blob/master/handheld/shaders/color/gba-color.glsl)
- [The fork's colour table](https://github.com/RetroGame66/slot/blob/5b146a33339cc615358f8a5824557fc7e0d6d5fb/crates/slot/src/app.rs#L403) and [game shader](https://github.com/RetroGame66/slot/blob/5b146a33339cc615358f8a5824557fc7e0d6d5fb/crates/slot-gfx/src/shaders.rs#L65)
- Screenshot: [Deorem, Metroid Wiki](https://www.metroidwiki.org/wiki/File:Deorem_zm.png). Game imagery © Nintendo.
