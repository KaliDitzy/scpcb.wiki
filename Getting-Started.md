## To Play
- [Download the latest stable release .exe here](https://github.com/KaliDitzy/scpcb/tree/master/Releases)

## Compiling From Source
### Setup
- Install [Blitz3D from itch.io](https://blitzresearch.itch.io/blitz3d) (23.9 MB)
  - Suggested contribution is $15; it's possible to download for free as well
  - If you get a Microsoft Defender pop up you'll need to select Run Anyway (and allow changes)
  - Default install location is `C:\Blitz3D`
    - Make a note of where you install it for the next step
- Make a local clone of the [the scpcb repo](https://github.com/KaliDitzy/scpcb/)
  - Copy all files from [the Blitz3D folder in the scpcb repo](https://github.com/KaliDitzy/scpcb/Blitz3D) into the local directory you installed Blitz3D to and select Replace files when prompted
  - This will update the `Blitz3D/bin/` and `Blitz3D/userlib/` with the game's requirements
- Download the [4GB patch](https://ntcore.com/files/4gb_patch.zip) (44.00 KB) for x64 hardware
  - Unzip and keep the .exe in the repo
  - Note that the game generally won't be stable on x64 systems without using this to patch the exe first

## Compiling
- Run Blitz3D
- Open the "Main.bb" file in the scpcb repo using the folder icon
- Choose Program > Create Executable
- Save it to the repo (name it whatever you want)
- For x64:
  - Run `4gb_patch.exe` and select the new .exe file you created with Blitz3D
    - It should notify you that the .exe has been successfully patched

## Run Without Compiling
- Run Blitz3D
- Open the "Main.bb" file in the scpcb repo using the folder icon
- Click rocket icon to run it directly from Blitz3D