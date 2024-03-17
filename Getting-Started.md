## Installation
> Containment Breach is a very old and very unstable game by modern standards. Getting it to compile is very hard compared to other games, it's written with outdated (or now nonexistent!!) software, and for anything above Windows 7 you'll have to fight to get it to obey you. I got it working on Windows 10, but it took a full week.<sup>[1]</sup>

### Steps
- Install [Blitz3D from itch.io](https://blitzresearch.itch.io/blitz3d)
  - Suggested contribution is $15; it's possible to download for free as well
  - If you get a Microsoft Defender pop up you'll need to select Run Anyway (and allow changes)
  - Default install location is `C:\Blitz3D`
    - Make a note of where you install it for the next step
- Download the [4GB patch](https://ntcore.com/files/4gb_patch.zip) (44.00 KB) for x64 hardware (generally won't be very stable otherwise)
  - Unzip and run `4gb_patch.exe` and select the `Blitz3D.exe` file to patch it
  - By default this will be `C:\Blitz3D\Blitz3D.exe`
  - It should notify you that the .exe has been successfully patched
- Download [mavless_bin.zip](https://www.dropbox.com/s/6pvl4sdldd8kxqy/mavless_bin.zip?dl=1) (1.20 MB) and place the contained 'bin' folder inside of the Blitz3D folder, replace files as necessary.
- The repo contains .decls files, place these the userlibs folder of Blitz3D.
- [download the source code from GitHub](https://github.com/Regalis11/scpcb/archive/master.zip). Unzip the folder "scpcb-master" in a place of your choice; this will be your working directory to house the source code for the game and where you'll be keeping the changes to the game.

the .exe that the source code comes with is outdated (its the v1.3.11 .exe), when v1.3.12 comes around it will be updated.

Use [CBRE-EX](https://github.com/AnalogFeelings/cbre-ex) for making rooms instead of Worldcraft or Sledge/CBRE.


[1]: <https://undertowgames.com/forum/viewtopic.php?t=11095> "Modding CB in 2019 - An updated guide for 1.3.11"
