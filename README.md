# Legend of the River King 2 (Rumble Redux)

## What This Is

When _Kawa no Nushi Tsuri 4_ was released in Japan, it came in a large yellow cartridge with rumble support.

![big_yellow_cart.png](imgs/big_yellow_cart.png)

When it was localised for international markets as _Legend of the River King 2_, it lost something in the process.

![us_release.png](imgs/us_release.png)

But even though the rumble hardware for it wasn't included, the code for it was still there. If the unmodified rom is flashed onto a cart like the one from [InsideGadgets](https://shop.insidegadgets.com/product/gameboy-4mb-32kb-fram-flash-cart-ultra-low-power/), it will rumble. And if the rom file is played on a third-party system that supports rumble, then that system will rumble as long as the system is aware that it _should_ rumble.

And that's what this patch does: make third-party systems aware that it should rumble, as well as restoring the deleted main menu item that lets you turn rumble off.

## How to Do That?

Download the .bps file from [the releases.](https://github.com/g026r/riverking2/releases/latest) Apply it to a copy of the game using your favourite patcher. Play & hopefully enjoy.

### I Don't Know How to Patch. Can You Give Me the ROM?

No.

## What Does It Do?

In essence, Legend of the River King 2 still supports rumble. But [the cartridge header,](https://gbdev.io/pandocs/The_Cartridge_Header.html) which is what aftermarket systems use to determine the hardware on the cartridge that they need to emulate, doesn't identify it as supporting rumble. This patch changes the header to report that the cart has rumble hardware & re-enables the hidden menu item that let you toggle it on & off at the start.

### What Does This Add That the 2024 Patch Up On romhacking.net Doesn't Have?

The older patch on RHDN has two issues that make it slightly less than the original Japanese release:

* It doesn't work if your device uses the Nintendo's original Game Boy or Game Boy Color boot sequence
* You can't turn rumble off if you don't want it enabled

The first is an issue with the header: the RHDN patch changes the cart's hardware identifier in the header, but it doesn't change [the stored header checksum](https://gbdev.io/pandocs/The_Cartridge_Header.html#014d--header-checksum) that is validated during [the official boot sequence.](https://gbdev.io/pandocs/Power_Up_Sequence.html) This is mostly a problem on the Analogue Pocket's OpenFPGA cores or if you flash the patched rom to a single-game flash cart & run it on original hardware. It's also an easy fix: all you need to do is change the stored header checksum to the correct value.

The second issue is slightly more involved: the Japanese release contained a 3rd menu item on the main menu screen that let you toggle rumble on and off.

![jpn_release.png](imgs/jpn_release.png)

And that menu item is still technically there in the international releases. You just can't see or select it.

In order to make use of it, you need to change the value that tells the code how many menu items are present. And if you want to be able to tell what state it's in, you need to load in new graphics & swap them when you toggle the menu. (The original code did toggle one graphics tile. But it was in the middle of the line &mdash; hardly useful for an on/off indicator.)

And with this patch applied, that's what you get:

![rumble_on.png](imgs/rumble_on.png) ![rumble_off.png](imgs/rumble_off.png)

### Are There Any Limitations?

There's just one, really. If you check various lists, you'll see that _Legend of the River King 2_ is marked as a Super Game Boy enhanced game but nobody seems sure how it's enhanced. And that's because, though the system is able to detect that it's running in a Super Game Boy, what it does when it detects a SGB is lock the rumble feature into the "off" state. And since rumble wasn't included in the international releases&hellip;

In keeping with that, this patch causes the game to show the third menu item when played on a Super Game Boy. But, similar to the Japanese release, changing it from "off" is disabled.

![sgb.png](imgs/sgb.png)
