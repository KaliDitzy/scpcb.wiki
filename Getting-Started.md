## Installation
> Containment Breach is a very old and very unstable game by modern standards. Getting it to compile is very hard compared to other games, it's written with outdated (or now nonexistent!!) software, and for anything above Windows 7 you'll have to fight to get it to obey you. I got it working on Windows 10, but it took a full week.<sup>[1]</sup>

### Steps
- Install [Blitz3D from itch.io](https://blitzresearch.itch.io/blitz3d) (23.9 MB)
  - Suggested contribution is $15; it's possible to download for free as well
  - If you get a Microsoft Defender pop up you'll need to select Run Anyway (and allow changes)
  - Default install location is `C:\Blitz3D`
    - Make a note of where you install it for the next step
- Make a local clone of the [the scpcb repo](https://github.com/KaliDitzy/scpcb/)
  - Copy all .decls files from [the scpcb repo](https://github.com/KaliDitzy/scpcb/) into `...Blitz3D/userlibs`
  - Unzip [mavless_bin.zip from the scpcb repo](https://github.com/KaliDitzy/scpcb/blob/master/mavless_bin.zip) (1.20 MB)
  - Copy over the contained 'bin' folder from mavless_bin.zip to `...Blitz3D/` and choose replace files to update the contents of `...Blitz3D/bin`
  - In Blitz3D open the "Main.bb" from the scpcb repo
    - Choose Program > Create Executable
      - Name it whatever you want and keep track of where it is for the next step
- Download the [4GB patch](https://ntcore.com/files/4gb_patch.zip) (44.00 KB) for x64 hardware (generally won't be very stable otherwise)
  - Unzip and run `4gb_patch.exe` and select the .exe file you created with Blitz3D to patch it
  - It should notify you that the .exe has been successfully patched


the .exe that the source code comes with is outdated (its the v1.3.11 .exe), when v1.3.12 comes around it will be updated.

Use [CBRE-EX](https://github.com/AnalogFeelings/cbre-ex) for making rooms instead of Worldcraft or Sledge/CBRE.


[1]: <https://undertowgames.com/forum/viewtopic.php?t=11095> "Modding CB in 2019 - An updated guide for 1.3.11"
