Slot corrects the colours of the RG SP's and RG34XX SP's screens to the standard white and contrast curve that games are made for.

## How to use it

It's always on for those two devices, and there's nothing to set. Other devices are unchanged.

## What it corrects

I measured an RG SP's screen with an i1d3 colorimeter and Warm2, my own display calibration software. Warm2 is still in development. It built the correction table from the measurements. The table has 256 steps for each of red, green and blue, and brings the screen to:

- a D65 white point, the standard daylight white that games and photos are made for,
- a gamma of 2.2, the standard curve between dark and light.

Each line below is one colour channel of the RG SP's table. It shows the level slot draws on the left-to-right axis, and the level the hardware sends to the screen instead.

<p align="center"><img src="images/rgsp-lut-curves.svg" width="80%" alt="Line chart of the RG SP correction table. Red stays close to no correction and ends at 255. Green ends at 234 and blue at 222, below the no-correction line. All three sit slightly above it in the dark levels."></p>

The change is easier to see as a difference from no correction:

<p align="center"><img src="images/rgsp-lut-change.svg" width="80%" alt="Line chart of how much the table changes each level. All three channels are raised by up to 9 to 15 levels in the darks, peaking near level 32. Toward white, red returns to 0, green falls to minus 21 and blue to minus 33."></p>

- Toward white, the table turns green down by up to 21 levels and blue by up to 33. On its own, the panel's white is blue-green, and this brings it to neutral D65 white.
- In the darks, all three channels go up by 9 to 15 levels. On its own, the panel shows shadows darker than the standard curve, and this opens them up.

This is a simulation of the shelf with and without the table, worked out from the table itself:

<p align="center">
<img src="images/rgsp-uncorrected-simulated.png" width="48%" alt="The shelf as the uncorrected panel shows it: a cool, blue-green cast, with a grey ramp that ends in a bluish white">
<img src="images/rgsp-corrected.png" width="48%" alt="The same shelf with the correction: warmer, neutral colours, and a grey ramp that ends in a neutral white">
</p>
<p align="center">Without the table (left) and with it (right). Simulated, not photographed.</p>

The same simulation on three games, with the [Authentic shader](Authentic-shader):

<p align="center">
<img src="images/rgsp-authentic-gba-uncorrected.png" width="48%" alt="Advance Wars on GBA as the uncorrected panel shows it, with a cooler, blue-green cast">
<img src="images/rgsp-authentic-gba-corrected.png" width="48%" alt="Advance Wars on GBA with the correction, in neutral colours">
</p>
<p align="center">
<img src="images/rgsp-authentic-gbc-uncorrected.png" width="48%" alt="Super Mario Bros. Deluxe on GBC as the uncorrected panel shows it, with a cooler, blue-green cast">
<img src="images/rgsp-authentic-gbc-corrected.png" width="48%" alt="Super Mario Bros. Deluxe on GBC with the correction, in neutral colours">
</p>
<p align="center">
<img src="images/rgsp-authentic-gb-uncorrected.png" width="48%" alt="Metroid II on Game Boy as the uncorrected panel shows it, with a cooler, blue-green cast">
<img src="images/rgsp-authentic-gb-corrected.png" width="48%" alt="Metroid II on Game Boy with the correction, in neutral colours">
</p>
<p align="center">Without the table (left) and with it (right). Simulated, not photographed.</p>

The simulation reverses the table one channel at a time and assumes a standard screen. Both halves use the same brightness scale, so the panel's own white fits. That's why the corrected side looks a little dimmer: reaching D65 means giving up some of the panel's green and blue.

The RG34XX SP has its own table. Slot reads the exact model from BaseOS and picks the right table, so a table never lands on a screen it wasn't made for.

## What it costs

Nothing. The H700's display hardware applies the table as it sends each frame to the screen, after slot has drawn it. It covers games and menus alike, and adds no work for the CPU or GPU.

Official NextUI uses the same display hardware, but with a simpler table built from red, green and blue gains, so it doesn't correct the gamma curve. The measured tables are also in [my NextUI fork](https://github.com/pvaibhav/NextUI).
