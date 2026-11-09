Turn cheats on and off from a game's in-game menu. Each release includes a pack of the libretro cheat database for Game Boy, Game Boy Color and GBA games.

## How to use it

1. Put `Cheats.pack` from the [release page](https://github.com/pvaibhav/slot/releases) in the card's `Cheats/` folder.
2. Start a game on the mGBA core, and open the in-game menu.
3. Open **Cheats**, between Screenshots and Settings. Each cheat has an On/Off switch. Press A, Left or Right to flip it.

<p align="center"><img src="images/cheats.png" width="70%" alt="The Cheats page for Super Mario Bros. Deluxe, listing cheats such as Always Have Fire with On and Off switches, over the dimmed game"></p>

The change reaches the game at once. Slot remembers which cheats are on for each game, and turns them back on the next time you play it.

The Cheats row shows only for games that have cheats.

## Where cheats come from

`Cheats.pack` holds the libretro database's GameShark and Game Genie codes for 2,503 game dumps, in 2 MB. Slot finds a game's cheats by the ROM's checksum, so they work whatever the file is called.

To use your own cheats, put a RetroArch `.cht` file with the same name as the ROM in `Cheats/GBA`, `Cheats/GB` or `Cheats/GBC`. Slot uses it instead of the pack.

## Limits

Cheats work on mGBA only. gpSP rejects the database's encrypted codes and holds 20 codes at most. Gambatte has no cheat support yet.

Slot leaves out CodeBreaker "hook" codes. With a hook, mGBA applies cheats only when the game reaches that address, which a different revision of the game may never do. Without one, mGBA applies every cheat on every frame.
