Each game on the shelf is a cartridge with a label. With `Artwork.pack` on the card, slot labels your carts from it without a network connection.

<p align="center"><img src="images/carousel.gif" width="70%" alt="Scrolling the cart shelf across Game Boy Advance, Game Boy and Game Boy Color carts, each with its label"></p>

## How to use it

`Artwork.pack` holds 5,472 ready-made labels in one 125 MB download: 1,555 for Game Boy, 1,274 for Game Boy Color and 2,643 for GBA. Put it from the [release page](https://github.com/pvaibhav/slot/releases) in the card's `Labels/` folder. Slot labels every game the pack knows the next time it starts.

For games the pack doesn't know, use upstream's **Fetch Missing Art** in the **Network** menu.

## How it works

The pack holds cart front images from [LaunchBox](https://gamesdb.launchbox-app.com) for Game Boy, Game Boy Color and GBA games. Slot finds a game's label by the ROM's checksum, matched against the No-Intro list of known dumps, so a label is found whatever the ROM file is called.

For Game Boy and Game Boy Color, most of LaunchBox's cart images are fan-made renders, so the pack uses those where there's no photo. When a region has no image, it uses another region's.
