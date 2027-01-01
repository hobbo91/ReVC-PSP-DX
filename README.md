# ReVC-PSP-DX

**GTA Vice City for the PSP.**

Highly optimised port of the reVC game code with its own PSP renderer, and a graphical converter that turns your original PC copy of the game into PSP data. **No game files or assets are included**.

If you've tried other ports of this game on the original PSP and weren't too impressed, I'd recommend giving this one a try :) 

<table>
  <tr>
    <td><img src="screens/pic_0001.png" width="100%" alt="Ocean Drive"></td>
    <td><img src="screens/pic_0003.png" width="100%" alt="Cheats menu"></td>
  </tr>
  <tr>
    <td><img src="screens/pic_0004.png" width="100%" alt="Graphics setup"></td>
    <td><img src="screens/pic_0002.png" width="100%" alt="Flying a helicopter"></td>
  </tr>
</table>

[Download the latest release](../../releases/latest)

---

## What it does

* **Runs on every PSP**: 1000, 2000, 3000 and Go/Street
* Insane levels of optimisation mean the game will run at 30fps most of the time, even higher on overclocked hardware (including PSP-1000) and with reasonable frame pacing. 
* **1.1 is faster again**: the game misses the PSP's processor cache 13 to 19% less often for its code and 16 to 20% less for its data than 1.0.0, with nearly half a megabyte more free memory on a PSP-1000
* **1.2 starts faster**: about a fifth quicker from starting the game to playing
* By default targets PS2 levels of draw distance, detail and world density (on PSP-2000+)
* **Graphics presets** for PSP-1000 and PSP-2000/3000 (or set your own). Note: For PSP-2000/3000/Go/Street be sure to **enable "Use Extra Memory" if using ARK** as the game utilises the full 64MB RAM and enables the 4MB EDRAM. The presets aim for a balance of frame rate and world density... GTA is less fun when there's no people or traffic, reducing vehicle/ped density in Graphics Settings will speed things up considerably. 
* **Simple graphical convertor tool** supports both folder and ISO format - also very flexible on which release of the original game you have (e.g. 2 disk / single DVD ISO, repack, retail installer.etc).
* **Stories-style** control layouts, plus an optional Stories HUD and scaling: Change this in Display Settings
* **Stories-style free camera** on foot: L + stick swings the camera round Tommy, with **fine aim** in scopes, and an optional **free camera in cars** (Options > Controls). Pick **Linear camera** there for one that turns and stops with the stick at once, more like a mouse
* **Stories look**: the VCS timecycle's colours, with Stories lighting and glow. Pick it with **Atmosphere Preset** in Graphics Settings
* **Camera Control** (Display Settings): **Height** and **Distance** for the camera on foot and in vehicles
* **Show wanted level** (Display Settings): always, or only once the police are after you
* **Pause map** shows the name of the place under the crosshair
* GTA 6 style **GPS** to route to your waypoint, the next mission or just spawn there from the **Cheats menu**
* **Comprehensive cheats menu**, in nine sections that L and R skip between, with every PC cheat, teleporting, outfits, snow and more, opened with L + R + Select, or L + R + Start if you pick it in Options > Controls
* **Weather Profile** (Display Settings): Normal weather; Normal with Snow, where snow now and then drifts in out of cloudy skies and builds to the odd snow storm; or a whole **Winter** of snow, fog and storms. Missions keep their own weather
* **Save anywhere** from the pause menu's new Game page, and **Auto Save** (on by default) to a slot of its own after every mission passed, so it never overwrites your saves. You load back in at the safehouse you last saved at. **PC saves still work**: copy yours across and carry on, or take a PSP save back to the PC
* **Car reflections** in the paint's own colour, as on the PS2, with a strength from Off to High, and a **PS2 alpha test** that draws fences, palms and leaves as the PS2 does
* **Bigger, pin-sharp text** in the menus, map, subtitles and help boxes, and a **pin-sharp HUD** and radar in both HUD styles
* **Your language**: the port's own menus and messages are in French, German, Italian, Spanish and Russian as well as English
* **Analogue sensitivity** sets how fast the cameras and aiming turn, beside the dead zone, for gentle aiming or a quicker stick
* **33 new cheats**: bullets that explode, a horn that fires a cannon, crazy traffic, big heads, upside-down gravity, a black hole, meteor showers and **Chaos mode**, which picks something new for you as often as every 15 seconds, beside **Moon jump**, **Super punch**, **Indestructible vehicle** and **Freeze mission timers**
* **Player skins**: copy PC skins (BMP files) into the game folder's `skins` folder and pick one in Options > Player Setup
* Boots straight into your **latest save**; saves show in the XMB's Saved Data. Hold L+R for a second on boot to go to the Main Menu. 
* MP3s in `MUSIC/` play as a **radio station**, as per the PC/Xbox releases
* **Frame limiter** at 20, 25, 30, 40, 45 or 50 fps, or off, with a built-in frame rate counter (Graphics and Display Settings)
* Plays from a **memory stick folder or an ISO**

## Install

You need a PSP with custom firmware, [Faster Ark](https://github.com/PSP-Arkfive/FasterARK/) recommended, and a PC copy of Vice City: the installed game, the CDs or DVD, or images of them - the convertor tool is pretty flexible. 

1. Download the ReVC-PSP-DX converter tool for [Mac](https://github.com/hobbo91/ReVC-PSP-DX/releases/download/v1.3.1/ReVC-PSP-DX-tool-1.3.1-macos.dmg), [Windows](https://github.com/hobbo91/ReVC-PSP-DX/releases/download/v1.3.1/ReVC-PSP-DX-tool-1.3.1-win-x64.zip) or [Linux](https://github.com/hobbo91/ReVC-PSP-DX/releases/download/v1.3.1/ReVC-PSP-DX-tool-1.3.1-linux-x86_64.AppImage) from the release. The app is unsigned, you will need to `Open Anyway` in Windows or [allow in macOS](https://support.apple.com/en-us/102445). On Linux, make the AppImage executable (`chmod +x`).
2. Open it and point it at your copy of the game.
3. The app downloads the latest game from this Github repo. 
4. Save it as an ISO image or a folder you can copy to `PSP/GAME` 

On a PSP-2000 or later, turn on **extended memory** in ARK's settings (auto is fine for folder, must be `MAX`/`FORCED` for ISO), otherwise the game runs in its PSP-1000 profile - You can see the running profile in Graphics Settings. 

**Note:** For optimal results, **an overclock is strongly recommended**. You will also need a high quality memory stick, like a modern SanDisk MicroSD with adaptor. Use the [Overclock Stress Test](https://github.com/PSP-Arkfive/FasterARK) tool which ships with Ark5 to find a stable clock speed. 

## Controls

As in the PSP Stories games. Options > Controls has a second layout, you can also switch movement to the d-pad, and set the analog dead zone and sensitivity.

| Buttons | Does |
|---|---|
| **L + R** while it boots | Main menu instead of your latest save |
| **L + R + Select** | in-game Cheats menu |
| Hold **L + R + Start** | (Debug) Frame rate overlay (press again for more debug output) |

# PSP-1000

This took *a lot* of work to get running on PSP-1000, whilst you could argue the original PS2 only had 32MB memory, it did also have an extra 4MB of dedicated VRAM and a **much, much** faster bus speed. Most of the bottleneck in getting a game like this running on the PSP is the CPU and memory contention, and is probably why the original LCS/VCS games on PSP used a different engine. 

My intention wasn't just to prove it works, but make it something you might actually want to play. With that being said, there are sacrifices made to the draw distance and world density (number of cars, pedestrians) on the PSP-1000. 

The recommended way to run this port is with an Overclocked PSP-2000/3000 with a good quality, fast memory stick. 

## Thanks for playing! 

I've put a **huge** amount of time and effort into these projects, and hope to make "the impossible port" something you would actually want to play, and less like a vibe coded tech demo. All I ask for in return is tell your friends / share it online :) 

If you **really** liked it, and want to support more work like this, then  please feel free to [Donate](https://paypal.me/hobbo91) or [Buy me a coffee](https://buymeacoffee.com/hobbo91).

## Did you use AI to make this? 

It's a given that almost any software, let alone that made for the PSP in 2026 has been assisted by the use of AI tooling in one form or another. In this case, I used Claude Opus 5.5 to assist. 

With that being said, this isn't just prompt driven vibe-coded AI slop. Part of my IRL job involves C/Rust/Go/Python programming, without the use of AI tooling a port such as this one on a console released more than 20 years ago would probably never exist.  

## Credits

* The re3/reVC team for the game code
* aap for [librw](https://github.com/aap/librw) (MIT)
* Arseny Kapoulkine for [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT)
* The [pspdev](https://github.com/pspdev) project for the toolchain and SDK
* mrxenginner and the reVC contributors for `generic.txd`, `particle.txd` and `ps3btns.txd`
* HackMan128 for the [Stories HUD mod](https://libertycity.net/files/gta-vice-city/101888-stories-hud-hd-2.0.html)
* Sal_Leone for the [VCS timecyc](https://libertycity.net/files/gta-vice-city/161647-vcs-timecyc-for-vc.html), the Stories atmosphere
* aap for [skygfx](https://github.com/aap/skygfx_vc), whose Stories lighting and glow these follow
* Erorcun for [Snowfall like in Liberty City Stories](https://libertycity.net/files/gta-3/228858-snowfall-like-in-liberty-city-stories.html), the model for the snow

The licences that come with the code are in [LICENSES.md](LICENSES.md).

Not affiliated with Rockstar Games or Take-Two Interactive.

## Where's the source code?

Not public for now. It's still a work in progress and changing a lot, and given Rockstar's history with re3 and reVC I'm keeping this deliberately low-key. I may open it up later.

It's built on the reVC game code and librw, both credited above, and their licences come with every release in `LICENSES.txt`.

Found a bug? Open an [issue](../../issues). If you can, hold **L + R + Start** for 2 seconds, twice, to turn on the debug view (the second hold starts the log), make the problem happen again, then attach `revc.log` from `PSP/SAVEDATA/ReVC-PSP-DX/logs` on your memory stick. If the game froze, attach `hang.txt` from the same folder too.
