On a supported panel, slot runs the screen at 120 Hz. Games still run at their own speed of about 59.73 frames a second, but a new frame reaches the screen sooner. Run-Ahead is upstream slot's setting under Gameplay, off by default, for GBA games on mGBA. We measured it here to compare the two.

## Input lag

A test ROM reads the A button once per frame and shows the result one frame later, so run-ahead has a frame of delay it can remove. We pressed A in software 120 times per mode and timed how long the first changed picture took to reach the screen:

| Mode | Median | 95th percentile |
| --- | ---: | ---: |
| 60 Hz | 41.3 ms | 49.0 ms |
| 120 Hz | 32.8 ms | 40.6 ms |
| 60 Hz with run-ahead | 30.7 ms | 46.4 ms |

120 Hz takes about 8.5 ms off the median, one 120 Hz refresh. It doesn't halve the lag, because the game still reads input at its own rate. Run-ahead sometimes answers sooner, but it varies more and its slow presses are slower than at 120 Hz. This measures software input to the finished picture. It leaves out the button's own debounce and the LCD's response.

## What it costs

| Scene and core | Game FPS at 60 Hz | Game FPS at 120 Hz | Extra CPU at 120 Hz |
| --- | ---: | ---: | ---: |
| Advance Wars, mGBA | 59.741 | 59.734 | 2.4 points |
| Advance Wars, gpSP | 59.724 | 59.727 | 2.3 points |
| Mario Tennis: Power Tour, mGBA | 59.721 | 59.722 | 4.3 points |
| Mario Tennis: Power Tour, gpSP | 59.716 | 59.730 | 2.3 points |
| Tetris (GB), mGBA | 59.705 | 59.723 | 2.3 points |
| Mario Tennis (GBC), mGBA | 59.729 | 59.714 | 1.6 points |

100% CPU is one of the four cores. Every scene kept native speed at 120 Hz, with no audio dropouts.

Run-ahead costs far more. It runs every frame twice:

| Scene | Mode | CPU % | Average CPU clock | Game FPS |
| --- | --- | ---: | ---: | ---: |
| Advance Wars | 60 Hz | 87.7 | 989 MHz | 59.741 |
| Advance Wars | 60 Hz with run-ahead | 114.8 | 1,491 MHz | 59.305 |
| Power Tour | 60 Hz | 80.8 | 881 MHz | 59.721 |
| Power Tour | 60 Hz with run-ahead | 102.2 | 1,499 MHz | 59.574 |

With run-ahead the CPU runs near its top clock of 1,512 MHz, the chip gets 4 to 5°C warmer, and games lose a little speed. Some runs also dropped audio. That's why 120 Hz is on by default and Run-Ahead is off.

## Supported panels

Slot uses 120 Hz only on these exact model and panel pairs, at 720 by 480:

| BaseOS model | Panel driver | Evidence |
| --- | --- | --- |
| RG SP (`rgsp`) | `rg34xxsp_v1` | The full test above, on our own device |
| RG34XX SP (`rg34xxsp`) | `rg34xxsp_v1` | A live 120.14 Hz measurement; ROCKNIX also has a 120 Hz mode for it |
| RG34XX (`rg34xx`) | `fog_fj035fhd05_v1` | ROCKNIX has a 120 Hz mode for it; we have no device to test |

Other models that share a panel driver name can have a 640 by 480 panel, so slot checks the model, the panel and its timings together. Every other panel keeps its own refresh rate. Slot sets 120 Hz at start and again on wake, never during a game, and checks the result before using it.

## Game speed and sound

Each game runs at its console's own rate, not the screen's. Changing the refresh rate never changes game speed or audio pitch.
