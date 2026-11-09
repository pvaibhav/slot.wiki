Authentic draws the screen of the console you're playing, as it looks in room light: a Game Boy's green or grey panel with dark dots, or the dim, reflective colour screen of a Game Boy Color or Game Boy Advance. It includes the pixel grid, the shadow the dots cast on the panel behind them, the screen's slow fade, and the glass over it.

<p align="center">
<img src="images/authentic-gb.png" width="32%" alt="Metroid II on the Authentic Game Boy screen, green panel and blue-green dots, in the grey dmg-3x bezel with its battery light">
<img src="images/authentic-gbc.png" width="32%" alt="Super Mario Bros. Deluxe on the Authentic Game Boy Color screen, dark reflective colours and a pixel grid, in the black Pocket bezel">
<img src="images/authentic-gba.png" width="32%" alt="Advance Wars on the Authentic Game Boy Advance screen, cool reflective colours and a pixel grid">
</p>
<p align="center">Game Boy, Game Boy Color and Game Boy Advance, as slot draws them on the RG SP.</p>

## How to use it

Pick **Authentic** under **Settings > Screen > your system > Shader**, or from the in-game Screen menu. Each system keeps its own choice.

- On Game Boy, a **Model** row picks the original Game Boy, Pocket or Light.
- **Reflection** turns off the glass's shine. The shade the bezel casts on the screen stays. It's on by default.
- Authentic sets the colours and the screen's fade itself, so the Colour Correction, Frame Blending and Palette rows are hidden while it's on.

## What each screen is based on

| Screen | Colours and look |
| --- | --- |
| Game Boy | Harlequin's gameboy shader in its dmg-3x preset, with the TWB64 and PixelShift palettes. Middle shades turn blue-green, as in BGB's "reality" colours. |
| Game Boy Pocket | Harlequin's gb-pocket-3x preset, on its grey-olive panel. |
| Game Boy Light | The Pocket's settings, with TWB64's Light shades. Nobody has measured a real Light, so this is the best available guess. |
| Game Boy Color | BGB's "GBC reality" colours, which BGB made from photographs of the real screen under calibrated light, at the screen's true, dark brightness. |
| Game Boy Advance | Pokefan531's 2026 spectrophotometer measurements of the GBA screen, drawn at the GBC's brightness. At its measured contrast it looked foggy on a backlit screen. |

Up close, each game pixel is a separate dot with a thin gap around it. On the Game Boy, the dots cast a soft shadow down and to the left onto the panel behind them.

<p align="center">
<img src="images/authentic-gb-zoom.png" width="32%" alt="Samus from Metroid II, enlarged: dark ink dots on the green panel, with gaps between them and shadows offset down and left">
<img src="images/authentic-gbc-zoom.png" width="32%" alt="A castle from Super Mario Bros. Deluxe, enlarged: coloured pixels separated by a dark grid, wider between rows">
<img src="images/authentic-gba-zoom.png" width="32%" alt="Two soldiers from Advance Wars, enlarged: muted colours with faint gaps between the pixels">
</p>

On Game Boy, the flicker that games use for a third shade blends in grey before the colours go on, so it shows the LCD's own middle shade.

The screen's fade follows each panel's measured response. A GBA pixel settles in about 20 ms while it lightens and 10 ms while it darkens. An original Game Boy's takes 61 ms and 21 ms. See [GPU frame blending](GPU-frame-blending) for what that looks like.

## Bezels

At whole-number scale, Authentic's default bezels are cut from Harlequin's dmg-3x and gb-pocket-3x border art, with its glass, window shadow and power light. Outside the picture, the lit panel fills the rest of the screen.

## Speed and battery

Authentic does all its work on the GPU. Game Boy and Game Boy Color games then need less CPU, so the CPU can run slower and save battery. See [CPU speed and battery](CPU-speed-and-battery).

The shaders are also available for NextUI, at [pvaibhav/authentic-shaders](https://github.com/pvaibhav/authentic-shaders).
