This wiki explains how this fork of slot's features work and what they cost, in more detail than the README. Each page says what you get, then shows the measurements behind it.

All measurements come from an Anbernic RG SP (Allwinner H700, Mali-G31 GPU, four Cortex-A53 cores) running BaseOS.

## Pages

- [GPU frame blending](GPU-frame-blending): why Mix and Ghosting moved from the emulator to the GPU, and what it costs.
- [120 Hz and run-ahead](120-Hz-and-run-ahead): how much input lag each one removes, what it costs in CPU, and which panels support 120 Hz.
- [Fast-forward](Fast-forward): how fast fast-forward runs, and why heavy scenes run slower.
- [Colour correction compared](Colour-correction-compared): how slot's core colour correction compares with the presets in another slot fork.

The code lives at [pvaibhav/slot](https://github.com/pvaibhav/slot). Upstream slot is [BrandonKowalski/slot](https://github.com/BrandonKowalski/slot).
