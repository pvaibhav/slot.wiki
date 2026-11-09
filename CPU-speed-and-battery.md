Slot lets the CPU slow down when a game doesn't need full speed. That saves battery and keeps the device cooler, without slowing the game.

## How to use it

It's automatic. There's no setting.

## How it works

Linux picks the CPU's clock speed with a "governor". Slot uses two:

| When | Governor | What it does |
| --- | --- | --- |
| Menus, paused games, Game Boy and Game Boy Color games, and GBA games on gpSP | `schedutil` | Raises the clock only as far as the work needs |
| GBA games running on mGBA | `performance` | Keeps the clock at its 1,512 MHz maximum |

When a GBA game on mGBA pauses or ends, slot goes back to `schedutil`.

## Why GBA on mGBA runs at full speed

In our tests, GBA games on mGBA still missed frames under `schedutil`, and stopped missing them at full speed.

## How much it saves

On an RG SP with `schedutil`, Game Boy and Game Boy Color games ran at about 600 MHz, and GBA games at 550 to 1,000 MHz, out of the 1,512 MHz maximum.

Game Boy and Game Boy Color games need even less with the [Authentic shader](Authentic-shader), because it moves the screen's colours and fade from the CPU to the GPU. [GPU frame blending](GPU-frame-blending) does the same for Mix and Ghosting on every shader.
