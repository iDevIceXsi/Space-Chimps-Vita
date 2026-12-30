# Space Chimps for PS Vita

A free tool that builds the game for the PS Vita **from your own PS2 disc**. There is no game in here or in the download: no game code, pictures, sounds or movies. Everything of the game is made on your PC, from your disc, for you alone.

**100 % free, always. No money and no donations of any kind are accepted: this is purely a fun project, made for the love of the game.** If anyone asks you to pay for it, it does not come from me.

Port by TC, with help from Claude (the AI assistant by Anthropic). **Based on PS2RC by SandstoneDev**
https://github.com/SandstoneDev/PS2RC
Community: https://discord.gg/wV8x46ZTDu

## Disclaimer
**This is an unofficial, free, non-commercial fan project. It is not affiliated with, endorsed by, sponsored by or approved by Red Tribe, Brash Entertainment, Warner Bros., Vanguard Animation, 20th Century Fox, Sony, or any other developer, publisher or rights holder of the game, the film or the consoles.**

- **Credit for the game** belongs to Red Tribe, who made it, to Brash Entertainment, who published it, and to everyone who worked on it. Thank you for a great game.
- **All rights stay with their owners.** Space Chimps, its names, characters, story, art, music and trademarks belong to their respective owners. The names are used here only to say what this tool works with. PlayStation, PS2 and PS Vita are trademarks of Sony Interactive Entertainment.
- **No game files are included.** This page and the download have no disc image, no game program, no pictures, sounds, music or movies from the game, and no ready-made VPK. It is a build tool plus the port's own code, and it does nothing without your own disc image.
- **You need your own legal copy.** Use an image of a disc you own, and follow the law where you live. Do not ask here for disc images, VPKs or data folders, and do not post links to them.
- **Keep what you build to yourself.** The VPK and the data folder are made from your disc. Never share, upload or sell them.
- **No warranty.** You use this at your own risk.

**Rights holders:** if you have a concern about anything here, please open an issue on the GitHub page.

## Download
Get **Space_Chimps_Vita_1.00_TC.zip** from the [Releases page](https://github.com/iDevIceXsi/Space-Chimps-Vita/releases/latest).

## You need
- An image (.iso) of your own disc: the **USA version, SLUS-21783, version 1.03**. Other versions are refused.
- Windows 10 or 11, 64 bit, with internet for the first run and about **6 GB** free space.
- A PS Vita or PS TV that runs homebrew, with about **600 MB** free on the memory card.
- On the Vita: `libshacccg.suprx` in `ur0:data/`. Many homebrew games need it, so you may have it already. If not, the free app [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D/releases) by Rinnegatamante puts it there for you: install it, start it once, done.
- **One plugin, install it first:** **[lolita500](https://store.brewology.com/vita/ahomebrew.php?brewid=761)** by teakhanirons (CPU at 500 MHz). The port was made and tested with it. Without it expect the busy spots to run slower.

### Installing the plugin
1. Copy `lolita500.skprx` to `ur0:tai/` with VitaShell.
2. Open `ur0:tai/config.txt` and add this line right under the line `*KERNEL` that is already there:

       ur0:tai/lolita500.skprx

3. Restart the Vita.

**About lolita500:** it is an overclock, and it is always on, in everything you run. That means more heat and a battery that empties faster, and it is at your own risk. To switch it off, remove its line and restart the Vita.

## How it plays
The whole game, with all its movies, at 960x544. The game itself runs at a steady 30 pictures a second; the port draws one more between every two of them, so the screen shows up to 60.

**What has been tested:** the finished build was played on a real Vita, mostly the first level. The later levels were started and run on a PC, but not played through from start to end on the Vita. If something goes wrong later in the game, please open an issue and say where it was.

**Controls:** left stick moves, right stick turns the camera, X jumps (twice for a double jump), Square attacks and throws, Circle talks and picks up, **L aims, R shoots**, START pauses. (On the PS2 aiming and shooting were L2 and R2.)

**60 fps on or off:** press **SELECT + TRIANGLE** at any time. OFF shows the plain 30 fps of the game, without the extra pictures in between. The game remembers your choice.

## Build it (Windows)
1. Unpack the zip to a short place with plain letters, for example `C:\SpaceChimps`. Not the desktop, not OneDrive.
2. Drop your `.iso` on **DROP YOUR ISO HERE.bat**. If Windows shows a blue window: More info, Run anyway. It asks two things, answer Y or N: smooth 60 fps movies, and your own pictures for the bubble.
3. If you said Y to your own pictures, a page opens in your browser. Pick up to four and press Save. Nothing is uploaded.
4. Leave it alone until it says **DONE** (**ALL DONE** if you chose the smooth movies). That takes from about 15 minutes to an hour, depending on your PC. If you stop it, start it again: it goes on where it was.
5. **Your finished files** are in the new folder `SpaceChimps_Vita`, inside the folder you unpacked: `SpaceChimps.vpk` and the folder `data`. A window with them opens by itself, maybe behind your other windows.

The first run fetches the compiler and Python (57 MB, SandstoneDev's PS2RC-Vita converter) and a few free Python packages (46 MB; 16 MB more for the 60 fps movies). They stay in the folder `tools`; nothing is installed.

**Smooth 60 fps movies?** The tool asks at the start. Say Y and your graphics card (Intel, AMD or Nvidia) draws an extra picture between every two, made from your own disc. It takes a bit longer. Say N and you get the disc's own 30 fps. Changed your mind? Drop the `.iso` again and say Y: only the movies are made. They come last, so leave the window open until it says ALL DONE. If something goes wrong with them, the reason is in `movies60_log.txt`.

**Other pictures later?** Start **CHANGE BUBBLE PICTURES.bat**: the same page opens again and only the pictures of the VPK are changed. That takes seconds.

## Put it on the Vita
**The folder on the Vita must be named exactly `SCHIMP`.** It is the only place the game looks for its files:

    ux0:data/SCHIMP/

1. Install `SpaceChimps_Vita\SpaceChimps.vpk` with VitaShell.
2. Copy everything **inside** `SpaceChimps_Vita\data` to `ux0:data/SCHIMP/`.
3. Start the game. The first start takes longer.

**Never share the VPK or the data folder.** They are made from your disc. This port is free, always: if you paid for it, you were cheated.

## If something goes wrong
- The tool says STOPPED and why. The details are in `SpaceChimps_Vita\work\build.log`.
- The game stops by itself: look for `ux0:data/SCHIMP/crash.txt`. If the Vita shows its own error screen, there is a file `psp2core...` in `ux0:data/`. Send that with a word on where you were in the game.

## Linux
VitaSDK, Python 3.11 or newer with `pillow imageio-ffmpeg`, then:

    python3 build.py "Space Chimps.iso" --out SpaceChimps_Vita

`--plain` skips the pictures.

Credits: see [CREDITS.md](CREDITS.md). The licences are in the download, in `licenses/`.
