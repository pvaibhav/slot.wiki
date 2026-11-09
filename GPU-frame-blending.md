Frame Blending (Settings > Screen) smooths the flicker that many Game Boy and GBA games use for transparency. Some games show a sprite only on every other frame, and the real screen's slow response blended the two frames into a see-through image.

## What changed

This change arrived in v1.15.2-pvaibhav.3.

Slot used to ask the emulator core to blend frames. Each core did it differently, and gpSP had no Ghosting at all. Since November 2026 the emulator never blends. Slot blends on the GPU instead, for every shader and every core:

- **Off** shows each frame as the core draws it.
- **Mix** shows each frame half and half with the one before it.
- **Ghosting** fades each pixel the way the console's own LCD does. It uses the same response as the Authentic shader: a GBA pixel settles in about 20 ms while it lightens and 10 ms while it darkens, and a Game Boy (DMG) pixel takes 61 ms and 21 ms.

Authentic always ghosts, whatever the setting says. The blend runs on the game's own 240 by 160 picture, before slot scales it up, so it costs the same at any screen size.

## How it looks

A test ROM turns one pixel from black to white and back on every frame. This is what the RG SP's screen showed for that pixel in each mode:

<p align="center"><img src="images/frame-blending-flicker.svg" width="80%" alt="Eight frames of a pixel that alternates white and black. Off shows it alternating. Mix shows a steady middle grey. Ghosting on GBA shows light grey and near-black, a softer flicker."></p>

We read the pixel 24 times per mode, on a scale of 0 to 243:

| Mode | mGBA, old | gpSP, old | New, both cores |
| --- | --- | --- | --- |
| Off | 0 and 243 | 0 and 243 | 0 and 243 |
| Mix | steady 89 | steady 89 | steady 122 |
| Ghosting | 48 and 138 | steady 89 | 28 and 150 |

The new Mix sits exactly halfway between black and white. The cores' own mixing came out darker. The new Ghosting softens a flicker but doesn't hide it, because a real GBA screen doesn't hide it either. gpSP had no Ghosting before, so slot used Mix in its place.

## What it costs

We ran six scenes on the RG SP at 120 Hz with the Grid shader. Each figure is the median of two 10-second runs. CPU is the whole slot process, where 100% is one of the four cores. GPU is how busy the Mali GPU was at its lowest clock of 420 MHz. Core time is the emulator's work per frame, out of a 16.7 ms frame.

| Scene | Mode | CPU % old | CPU % new | GPU % old | GPU % new | Core ms old | Core ms new |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Advance Wars, mGBA | Off | 60.7 | 60.6 | 39.2 | 39.5 | 7.31 | 7.29 |
| | Mix | 62.3 | 65.9 | 39.8 | 44.1 | 7.48 | 7.31 |
| | Ghosting | 79.2 | 64.8 | 39.2 | 43.2 | 10.02 | 7.29 |
| Advance Wars, gpSP | Off | 67.2 | 67.6 | 40.8 | 39.1 | 6.95 | 7.01 |
| | Mix | 69.4 | 74.8 | 40.1 | 44.4 | 7.29 | 6.65 |
| | Ghosting | 68.4 | 74.8 | 41.0 | 43.9 | 7.24 | 6.66 |
| Mario Tennis: Power Tour, mGBA | Off | 42.6 | 42.8 | 39.9 | 39.3 | 4.26 | 4.27 |
| | Mix | 45.0 | 48.1 | 39.8 | 44.1 | 4.47 | 4.26 |
| | Ghosting | 61.6 | 48.7 | 39.2 | 45.1 | 7.04 | 4.25 |
| Mario Tennis: Power Tour, gpSP | Off | 51.8 | 52.1 | 40.0 | 40.0 | 4.49 | 4.48 |
| | Mix | 53.3 | 59.0 | 40.8 | 42.9 | 4.83 | 4.45 |
| | Ghosting | 53.9 | 60.0 | 41.0 | 43.1 | 4.83 | 4.42 |
| Tetris (GB), mGBA | Off | 60.9 | 60.8 | 37.1 | 37.0 | 5.47 | 5.44 |
| | Mix | 62.8 | 66.7 | 37.0 | 41.1 | 5.62 | 5.34 |
| | Ghosting | 75.1 | 67.0 | 37.2 | 41.8 | 8.30 | 5.34 |
| Mario Tennis (GBC), mGBA | Off | 70.0 | 69.6 | 37.2 | 38.1 | 6.96 | 7.02 |
| | Mix | 71.2 | 73.0 | 38.1 | 41.0 | 7.23 | 6.54 |
| | Ghosting | 73.2 | 73.5 | 37.2 | 40.9 | 8.25 | 6.66 |

Every run kept full game speed, 59.7 frames a second. The gpSP Ghosting rows in the old column are really Mix.

Off costs the same as before. Ghosting on mGBA got much cheaper. mGBA's own LCD ghosting took about 2.8 ms of every GB and GBA frame, and the GPU pass saves 8 to 14 points of CPU in three of the four scenes. Mix costs about 4 points more CPU than the cores' own mixing, and about 6 points on gpSP. The core does less work, but the extra GPU pass costs more on the thread that draws the screen. Both blended modes keep the GPU about 4 points busier, which is about 0.7 ms of each frame.

## Pausing, loading and resetting

If you change the blending while the game is paused, the paused picture updates straight away. Blending starts fresh after a state load, a reset, a colour or palette change, or a new game, so nothing of the old picture fades into the new one.
