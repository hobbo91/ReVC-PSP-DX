# ReVC-PSP-DX

**GTA Vice City for the PSP.**

A port of the reVC game code with its own PSP renderer, and a converter that turns your PC copy of the game into PSP data. No game files are included.

[Download the latest release](../../releases/latest)

---

## What it does

* Runs on **every PSP**: 1000, 2000, 3000 and Go, from one EBOOT
* **30 fps** cap as on PS2, with the PS2 version's look: its draw distance, traffic, colour filter, trails and car reflections
* **Graphics presets** for PSP-2000+ and PSP-1000, picked for the PSP it runs on, or tune your own (Custom) in Options > Graphics
* **Stories-style** controls, plus an optional Stories HUD
* **GPS** route to your waypoint or the next mission
* **Cheats menu**, with every PC cheat and more
* Boots straight into your **latest save**; saves show in the XMB's Saved Data
* Your own MP3s in `MUSIC/` play as a **radio station**
* **Sleep** at any time
* Plays from a **memory stick folder or an ISO**

## Install

You need a PSP with custom firmware such as ARK-4, and a PC copy of Vice City: the installed game, the CDs or DVD, or images of them.

1. Download the converter app for Mac or Windows from the release.
2. Open it and point it at your copy of the game.
3. Pick your memory stick, or save an ISO. The app downloads the game and writes everything.

On a PSP-2000 or later, turn on **extended memory** in ARK's settings, or the game runs in its PSP-1000 mode.

## Controls

As in the PSP Stories games. Options > Controls has a second layout, and can move walking to the d-pad.

| Buttons | Does |
|---|---|
| **L + R + Select** | Cheats menu |
| Hold **L + R + Start** | Frame rate overlay (press again for more) |
| Hold **L + R** while it boots | Main menu instead of your latest save |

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
