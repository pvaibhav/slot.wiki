This wiki explains what this fork of slot adds to [upstream slot](https://github.com/BrandonKowalski/slot), in more detail than the README. Each page says what you get and how to turn it on, then how it works and what we measured.

All measurements come from an Anbernic RG SP (Allwinner H700, Mali-G31 GPU, four Cortex-A53 cores) running BaseOS.

## Screen

- [Authentic shader](Authentic-shader): each console's own screen, as it looks in room light.
- [Panel colour calibration](Panel-colour-calibration): measured colour correction for the RG SP and RG34XX SP screens.
- [GPU frame blending](GPU-frame-blending): Mix and Ghosting on the GPU, for every shader and core.
- [120 Hz and run-ahead](120-Hz-and-run-ahead): lower input lag on supported panels, and how it compares with run-ahead.

## Battery

- [CPU speed and battery](CPU-speed-and-battery): when slot lets the CPU slow down, and how much it saves.

## Games

- [RetroAchievements](RetroAchievements): earn achievements online or offline, with Wi-Fi kept on during play.
- [Cheats](Cheats): turn cheats on and off from the in-game menu.
- [Cart labels](Cart-labels): label your carts offline with `Artwork.pack`.

## Background

- [Updates and releases](Updates-and-releases): how the fork follows upstream, and how to update.
- [Colour correction compared](Colour-correction-compared): slot's core colour correction against another fork's presets.
