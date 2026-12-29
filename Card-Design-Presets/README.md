# rEFInd OS card templates (1024x1024, 4x the final size)

Edit these in Photoshop, then export as a **256x256 PNG with transparent corners**.

- card_blank_placeholder.png: A blank card like the blank 360 tiles, this is the image you'll use to start base designs.
- card_guide_zones.png: **GUIDE ONLY**. Red = title zone, blue = subtitle zone (recommended to put INTERNAL STORAGE in this area to complete the feel of the 360). 

For icons of the OSes it is recommended to get SVGs of the icons/logos. That way you can place them lossless within frame and set their color freely. If you want to use regular image formats for the icons that is fine to just be aware of size and quality.

Coordinates at 1024px (divide by 4 for the final 256px):
- Card: x 24 to 1000, y 24 to 1000 (rounded edge optional)
- Art area: x 64 to 960, y 64 to 656 (896 x 592)
- Title text: starts x 72, y about 704, ~136 px tall text, color #3C3C3C, font Lato Regular
- Subtitle text: starts x 72, y about 872, ~88 px tall text, color #828282, font Lato Light

>[!IMPORTANT]
> Again, once the card is complete, **export the image as a 256x256 PNG with transparent corners**. If you export it any larger than that it will be resized by rEFInd to fit the selection size, bigger than 256x256 may come out blurry or soft in the menu compared to the other cards.
>
> rEFInd is also specific with file names so ensure each card is named correctly for the OS it is meant to represent.
>
> Example: A card meant for Windows should be named `os_win.png` or `os_win8.png` (win8 cards are used for any Windows version from 8 and above). A card meant for RedHat should be named `os_redhat.png`.
>
> For your file names look in the icons folder of rEFInd that you have flashed onto your flash drive and/or boot device, for me they are located in `EFI/boot/icons`.
>
> When exporting cards to the theme ensure you put them within the `Xbox360-Theme` folder so they are actually used by the theme.
