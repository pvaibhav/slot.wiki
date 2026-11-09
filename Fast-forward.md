Hold or lock fast-forward to run a game faster than normal. How much faster depends on the game and the scene, because the RG SP's CPU has to emulate every extra frame.

## How it works

Every 16.7 ms, slot runs as many game frames as fit in 14 ms of work, and shows only the last one. The frames in between skip drawing, which makes them cheaper. A light scene can fit several frames. A heavy scene may fit only one, and then fast-forward runs at normal speed until the scene gets lighter.

## How fast it runs

On mGBA, Metroid: Zero Mission ran at about 3 times normal speed in our tests. Advance Wars is heavier:

| Version | Advance Wars speed |
| --- | ---: |
| Before September 2026 | 1.23 to 1.29 times |
| September 2026 | 1.60 to 1.65 times |

The speed-up came from three fixes:

- Slot used to plan as if every frame had to be drawn, so it often refused frames it had time for. It now counts drawn and skipped frames separately.
- One slow frame could leave fast-forward stuck near normal speed until you let go. Slot now recovers on its own.
- Each rewind snapshot did its most expensive step twice. Now it does it once.

Slot also reads the buttons before it draws a frame, not after, so a press can show up one frame sooner.

In the heaviest Advance Wars scenes, one drawn frame takes 8 to 9 ms, so two frames don't fit and fast-forward slows to normal speed there.

## Things that don't change fast-forward speed

- Colour correction costs well under half a millisecond per frame, and frame blending runs on the GPU, not the CPU.
- 120 Hz gets a finished frame on screen sooner, but gives the emulator no extra time. See [120 Hz and run-ahead](120-Hz-and-run-ahead).
