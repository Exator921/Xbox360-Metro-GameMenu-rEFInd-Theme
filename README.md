# Xbox360-Metro-GameMenu-rEFInd-Theme

**A rEFInd theme designed after the Xbox 360 Metro dashboard's "My Games" menu.**

Tested with rEFInd v0.14.2

> [!IMPORTANT]
> This theme is not affiliated with or endorsed by Microsoft. Xbox and Xbox 360 are trademarks of the Microsoft Corporation. All assets are Photoshopped screenshots or recreation/inspiration designs to mimic the Xbox 360 "My Games" menu design as closely as possible.

![Image of the Xbox 360 Metro Dashboard "My Games" theme](https://github.com/Exator921/Xbox360-Metro-GameMenu-rEFInd-Theme/blob/main/Screenshots/xbox360-metro-gamemenu-linux.png)

The Xbox 360 Metro Dashboard "My Games" menu theme is an adaptation of the "My Games" menu from Xbox 360's Metro Dashboard. OS selections are styled using smaller versions of the Xbox 360's tiles in a more card-like form factor to fit within rEFInd. Other icons such as shut down, restart, or about are Photoshopped images from the dashboard or recreations of the icons I could source to fit within the theme.

> [!NOTE]
> If you have or find better-sourced icons, feel free to open an issue or PR with your findings :purple_heart:. For now this is what I could get.

By default, this theme is set up to support Windows 8 and above, Arch-based distros (like blendOS), and generic Linux distros, since cards for these OSes are already included. If you want to add more OSes, head over to the [Card-Design-Presets](https://github.com/Exator921/Xbox360-Metro-GameMenu-rEFInd-Theme/tree/main/Card-Design-Presets) folder and check its [README.md](https://github.com/Exator921/Xbox360-Metro-GameMenu-rEFInd-Theme/blob/main/Card-Design-Presets/README.md) for instructions on making your own.

## Installation

To install the theme first find your rEFInd directory on your boot device, you may have to mount the device in order to find it. This can easily be done on Linux with the following commands:

Find the disk target of the drive:
```
lsblk -f
```
Within the output of the command you're looking for a very small `vfat` partition, one labeled either `REFIND`, `SYSTEM` or `EFI` <br>
<sub>If the system has two drives installed, your rEFInd device *may* be listed under `sdc1`</sub>

With the disk target located now we can make a mount directory to access it:
```
sudo mkdir -p /mnt/refind
```
And with that we can actually mount it (Replace sdc1 with your disk target):
```
sudo mount /dev/sdc1 /mnt/refind
```
If you can access the mount location from your file manager create a `themes` folder within the `refind/EFI/boot` folder, if you can't access it from the file manager use this command:
```
sudo mkdir -p /mnt/refind/EFI/boot/themes
```
>[!NOTE]
> Depending how your rEFInd installed, the directory may be different that what shows in your file manager or this command threw an error cause the directory target doesn't exist. If you don't see boot as a folder in your file manager then look for a folder with a folder named `icons` in it, this folder is where you make the themes folder **(do not put it in `icons`, put it in the folder that contains the `icons` folder)**. If the command failed run `ls /mnt/refind/EFI` to see what folder you're actually looking for.

Then download the [Xbox360-Theme](https://github.com/Exator921/Xbox360-Metro-GameMenu-rEFInd-Theme/tree/main/Xbox360-Theme) folder and put it within the `themes` folder on your rEFInd boot device. Command to do this in terminal (replace [DOWNLOAD LOCATION] with the directory you downloaded the folder to. Also look at the previous note and remember the file path for your theme folder):
```
sudo mv [DOWNLOAD LOCATION]/Xbox360-Theme /mnt/refind/EFI/boot/themes
```

With the folder saved into `themes/Xbox360-Theme` you can now edit the `refind.conf` file to read for the theme, open the conf file with this command:
```
sudo nano /mnt/refind/EFI/boot/refind.conf
```
>[!NOTE]
> If you get a `No such file or directory` error or get a blank file, your conf file may be in a different spot. Run `sudo find /mnt/refind -name refind.conf` to get the actual file you're looking for.

At the very bottom of the file paste the following line:
```
include themes/Xbox360-Theme/theme.conf
```
>[!NOTE]
>If there is already an `include themes/...` line, or you want to replace an existing theme with this theme, comment out the line by putting `#` at the start of the line.

With that line added and the file saved the next time you boot into rEFInd it should have the theme applied!
