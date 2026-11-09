Slot corrects the colours of the RG SP's and RG34XX SP's screens to the standard white and contrast curve that games are made for.

## How to use it

It's always on for those two devices, and there's nothing to set. Other devices are unchanged.

## What it corrects

We measured an RG SP's screen and built a correction table from the measurements. The table has 256 steps for each of red, green and blue, and brings the screen to:

- a D65 white point, the standard daylight white that games and photos are made for,
- a gamma of 2.2, the standard curve between dark and light.

The RG34XX SP has its own table. Slot reads the exact model from BaseOS and picks the right table, so a table never lands on a screen it wasn't made for.

## What it costs

Nothing. The H700's display hardware applies the table as it sends each frame to the screen, after slot has drawn it. It covers games and menus alike, and adds no work for the CPU or GPU.

Official NextUI uses the same display hardware, but with a simpler table built from red, green and blue gains, so it doesn't correct the gamma curve. The measured tables are also in [pvaibhav's NextUI fork](https://github.com/pvaibhav/NextUI).
