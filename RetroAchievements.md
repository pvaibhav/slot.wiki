Slot earns RetroAchievements in Game Boy, Game Boy Color and GBA games, online or offline. An unlock shows a short banner with the achievement's badge, name and points, and a quiet chime.

## How to use it

1. Copy `Config/retroachievements.toml.example` to `Config/retroachievements.toml` on the card.
2. Fill in your account:

   ```toml
   enabled = true
   username = "your-ra-username"
   password = "your-ra-password"
   ```

3. Restart slot, and join Wi-Fi from **Network** in the shelf menu.

After the first login, slot keeps a login token under `Saves/RetroAchievements/`, and you can delete the `password` line. You can also use `token = "..."` with an emulator login token, such as one from NextUI. That's not the same as a RetroAchievements Web API key.

## Playing offline

While Wi-Fi is connected, slot prepares every game on the card in the background, the one you're playing first. It downloads each game's achievements and badge images. Once a game is ready, its cart gets a holographic trophy seal on the bottom-left of its label, and you can earn its achievements with no network.

<p align="center"><img src="images/achievement-seal-zoom.png" width="70%" alt="The Metroid: Zero Mission cart on the shelf, with a round holographic trophy seal on the bottom-left corner of its label"></p>

Slot saves each unlock to the card before the banner appears, so unlocks survive ejecting, shutting down and restarting. When Wi-Fi comes back, they sync to your account. A failed sync retries on its own, after 30 seconds at first and up to every five minutes.

A small icon left of the clock on the shelf shows the sync state. It turns while slot is preparing or syncing, shows progress while it downloads, and has an amber dot when work is waiting for the internet. When everything is up to date, it disappears.

## Wi-Fi during a game

Upstream slot turns Wi-Fi off when you insert a cart. In this fork, a game keeps a connection you already have, so unlocks and rich presence reach RetroAchievements while you play. A game never starts a connection itself, because a Wi-Fi scan can stall frames. Losing the connection, starting a link, or closing the lid turns Wi-Fi off until you're back on the shelf.

## What's supported

| Core | Systems |
| --- | --- |
| mGBA | Game Boy, Game Boy Color, GBA |
| gpSP | GBA |

Save states, rewind and fast-forward still work. Loading a state or rewinding resets an achievement's partial progress, so they can't award it by mistake.

Slot doesn't support hardcore mode, leaderboards or an achievement list. Achievements don't run during a two-player link on mGBA, because the memory belongs to two players. A ROM needs to be a version RetroAchievements knows.

## Keep your progress safe

Back up `Saves/RetroAchievements` with the rest of your card. It holds unlocks that haven't synced yet. Don't edit `unlocks.json`. Treat the config file and the saved token like a password.
