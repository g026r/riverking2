# Legend of the River King 2 (Rumble Restoration)

## What This Is

When _Kawa no Nushi Tsuri 4_ was released in Japan, it came in a large yellow cartridge with rumble support.

<img width="300" height="418" alt="Kawa no Nushi Tsuri 4" src="./imgs/big_yellow_cart.png" title="Shoo-bop-bop-bop-bop" />

When it was localised for international markets as _Legend of the River King 2_, it lost something in the process:

<img width="300" alt="Legend of the River King 2" src="./imgs/us_release.png" />

But even though the rumble hardware for it wasn't included, the code for it was still there. If the rom was flashed onto a cart like the one from [InsideGadgets](https://shop.insidegadgets.com/product/gameboy-4mb-32kb-fram-flash-cart-ultra-low-power/), it would rumble. And if the rom file was played on a third-party system that supported rumble, then that system would rumble as long as the system was aware that it _should_ rumble.

## How to Do That?

Download the .bps file from the releases. Apply it to a copy of the game using your favourite patcher. Play & hopefully enjoy.

### I Don't Know How to Patch. Can You Give Me the ROM?

No.

## What Does It Do?

In essence, Legend of the River King 2 still supports rumble. But [the cartridge header,](https://gbdev.io/pandocs/The_Cartridge_Header.html) which tells various aftermarket systems what hardware on the cartridge it needs to emulate, doesn't identifiy it as supporting rumble. This patch changes the header to report that the cart has rumble hardware & re-enables the hidden menu item that let you toggle it on & off at the start.

### What Does This Add That the Patch Up On romhacking.net Doesn't Have?

The patch on RHDN has two issues that make it slightly less than the original Japanese release:

* It doesn't work if your devices uses the official Nintendo Game Boy or Game Boy Color boot sequence
* You can't turn rumble off if you don't want it enabled

The first is an issue with the header: the RHDN patch changes the cart's hardware identifier in the header, but it doesn't change the header checksum value which is validated in the official boot sequence. This is mostly a problem on the Analogue Pocket OpenFPGA cores or if you flash the patched rom to a single-game flash cart & run it on original hardware. It's an easy fix: change the header checksum to the correct value.

The second issue is slightly more involved: the Japanese release contained a 3rd menu item on the main menu screen that let you toggle rumble on and off.

<img alt="Kawa no Nushi Tsuri 4 menu screen" src="./imgs/jpn_release.png" />

That menu item is still technically there in the international releases. You just can't see or select it.

In order to make use of it, you need to change the value that tells the code how many menu items are present, as well as load in new graphics & swap them when you toggle the menu. (The original code did toggle one graphics tile. But it was in the middle of the line &mdash; hardly useful for an on/off indicator.)

<img alt="Menu screen, rumble on" src="./imgs/rumble_on.png" />

<img alt="Menu screen, rumble off" src="./imgs/rumble_off.png" />

### Are There Any Limitations?

There's just one, really. If you check various lists, you'll see that _Legend of the River King 2_ is marked as a Super Game Boy enhanced game but nobody seems sure how it's enhanced. And that's because, though the system is able to detect that it's running in a Super Game Boy, what this does is cause the system to disable rumble. And since rumble wasn't included in the international releases&hellip;

In keeping with that, this code does still show the third menu item when played on a Super Game Boy. But, similar to the Japanese release, changing it from "Off" is disabled.

<img alt="Menu screen on Super Game Boy, rumble off and item disabled" src="./imgs/sgb.png" />