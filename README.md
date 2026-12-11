# ReVC-PSP-DX

**GTA Vice City for the PSP.**

Highly optimised port of the reVC game code with its own PSP renderer, and a graphical converter that turns your original PC copy of the game into PSP data. **No game files or assets are included**.

If you've tried other ports of this game on the original PSP and wasn't too impressed, I'd recommend giving this one a try :) 

[Download the latest release](../../releases/latest)

---

## What it does

* **Runs on every PSP**: 1000, 2000, 3000 and Go/Street
* Insane levels of optimisation mean the game will easily run at 30fps, even higher on overclocked hardware (including PSP-1000). You can increase the frame limiter in Graphics Settings.  
* Targets PS2 levels of draw distance, detail and world density
* **Graphics presets** for PSP-2000+ and PSP-1000 (or set your own). Note: For PSP-2000/3000/Go/Steet be sure to **enable "Use Extra Memory" if using ARK** as the game utilises the full 64MB RAM and enables the 4MB EDRAM.   
* Easy to use convertor tool supports both folder and ISO format - also flexible on which release of the original game you have (e.g. 2 disk / single DVD ISO.etc).
* **Stories-style** control layouts, plus an optional Stories HUD and scaling: Change this in Display Settings
* GTA 6 style **GPS** to route to your waypoint, the next mission or just spawn there from the **Cheats menu**
* **Comprehensive cheats menu**, with every PC cheat, teleporting and more
* Boots straight into your **latest save**; saves show in the XMB's Saved Data. Hold L+R for a second on boot to go to the Main Menu. 
* MP3s in `MUSIC/` play as a **radio station**, as per the PC/Xbox releases
* Built in frame rate counter, enable it in Display Settings
* Plays from a **memory stick folder or an ISO**

## Install

You need a PSP with custom firmware, [Faster Ark](https://github.com/PSP-Arkfive/FasterARK/) recommended, and a PC copy of Vice City: the installed game, the CDs or DVD, or images of them.

1. Download the converter app for Mac or Windows from the release.
2. Open it and point it at your copy of the game.
3. Pick your memory stick, or save as ISO format. The app downloads the latest game from Github and writes everything.

On a PSP-2000 or later, turn on **extended memory** in ARK's settings, or the game runs in its PSP-1000 profile mode.

## Controls

As in the PSP Stories games. Options > Controls has a second layout, you can also switch movement to the d-pad / set the analog dead zone.

| Buttons | Does |
|---|---|
| **L + R** while it boots | Main menu instead of your latest save |
| **L + R + Select** | in-game Cheats menu |
| Hold **L + R + Start** | (Debug) Frame rate overlay (press again for more debug output) |

## Thanks for playing! 

I've put a **significant** amount of time into this project, and hope to make "the impossible port" something you would actually want to play and not just feel like a tech demo. All I ask for in return is tell your friends / share it online :) 

If you **really** liked it, and want to support more work like this, then you can [Buy me a coffee](https://buymeacoffee.com/hobbo91).

## Did you use AI to make this? 

It's a given that almost any software, let alone that made for the PSP in 2026 has been assisted by the use of AI tooling in one form or another. In this case, I used Claude Opus 5.5 to assist. 

With that being said, this isn't just prompt driven vibe-coded AI slop. Part of my IRL job involves C/Rust/Go/Python programming, without the use of AI tooling a port such as this one on a console released more than 20 years ago would probably never exist.  

## Credits

* The re3/reVC team for the game code
* aap for [librw](https://github.com/aap/librw) (MIT)
* Arseny Kapoulkine for [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT)
* The [pspdev](https://github.com/pspdev) project for the toolchain and SDK
* The FFmpeg developers for FFmpeg (LGPL), which the converter app uses for the movies
* mrxenginner and the reVC contributors for `generic.txd`, `particle.txd` and `ps3btns.txd`
* HackMan128 for the [Stories HUD mod](https://libertycity.net/files/gta-vice-city/101888-stories-hud-hd-2.0.html)

The licences that come with the code are in [LICENSES.md](LICENSES.md).

Not affiliated with Rockstar Games or Take-Two Interactive.
