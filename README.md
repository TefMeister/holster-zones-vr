# Holster Zones: move and resize the holster spots on the body in VR

<img src="app/holster_zones.png" width="96">

A small desktop window for VR holsters, the sister of [Grip Zones](https://github.com/TefMeister/grip-zones-vr).
**For now it works with one game: Visceral RE8 (Resident Evil Village VR).** Every place on the body where a hand takes
something is a row: the four quick-slot spots (right shoulder, right hip, left hip, left shoulder), the knife, the medicine and
the ammo pouch. Open a row with its arrow and the game shows that spot as an orange-and-white sphere; its sliders move it back /
forward, down / up and left / right, and the four quick-slot spots also have a size (how close the right hand must come). The
row's title says live how far the nearer hand is, and turns green when the hand is inside. **RESET** gives a spot back to the
mod's own place.

**SITTING** moves every holster forward together, by the distance on its slider (30 cm to start with), so they can be reached
from a chair. While the window is closed and SITTING is on, the game marks the spot nearest either hand with a small sphere.

Made 2026-11-14 for playing seated: Window View hangs this window in VR, the same way as Hand Poser and Grip Zones. The − and + buttons step half a centimetre.
The controller, through Window View (the same as Hand Poser since 2026-11-24): **LT** on a part ticks its section box (the left stick then walks the sliders of every ticked section), **left stick** picks a slider (a yellow frame), **right stick** tunes it, or every ticked slider in the ticked sections (left / right −1 / +1, up / down −5 / +5, held repeats), **A** ticks the picked slider, **B** unticks the section's sliders, **X** undo / **Y** redo on the last slider used only (the window's one ↶ ↷ pair does the same), and while a grip holds a window nothing here moves. Not worn yet.

## Get it

**Download:** [HolsterZones-v1.4.zip](https://github.com/TefMeister/holster-zones-vr/releases/download/v1.4/HolsterZones-v1.4.zip)
(v1.4, 2026-12-14; check it against `SHA256SUMS.txt` on the [release page](https://github.com/TefMeister/holster-zones-vr/releases/tag/v1.4)).
Unzip, right-click `install.ps1`, choose **Run with PowerShell**; no administrator rights needed. Tested: the built-in
self-test, 13 checks, all pass (2026-11-18, again 2026-12-14 for v1.4), and the controller test against a pretend game
and pretend controllers passes (2026-12-14); v1.4's controller layout and the ammo pouch's size slider (v1.3) have not
been used in a headset yet.
Lanes can install it for you too.

Or build it yourself: `build.bat` (only the C# compiler that ships with Windows), then
`dist\HolsterZones.exe --selftest build\selftest` (no game needed), then `install.ps1` (right-click, **Run with PowerShell**).
A **Holster Zones** icon appears on the desktop; no administrator rights are needed. The game half (the holster script that
reads the window's file and draws the sphere) is part of Visceral RE8 itself; without it the window opens but has nothing to move.

## "Unknown Publisher"

Holster Zones is not signed with a paid certificate, so Windows may call it "Unknown Publisher", and PowerShell may ask before it runs `install.ps1` from a downloaded zip. That is expected for a small free tool and it is safe to go on: choose **Run** (or right-click the zip, **Properties**, tick **Unblock**, then unzip again).

## Taking it off

Close it, then delete the folder `%LOCALAPPDATA%\Programs\HolsterZones`, the **Holster Zones** icon on the desktop, and its settings folder `%APPDATA%\HolsterZonesVR`. The holster spots you saved sit in each game's own folder (under `reframework\data`) and belong to that game's mod: leave them, unless you are taking the mod off too.

## How it talks to the game

Three small files in the game's `reframework\data\visceral_re8\` folder: `holster_zones.json` (written here: SITTING and each
spot's move and size, in metres), `holster_zones_open.json` (written here: the open row), `holster_zones_state.json` (written
by the game four times a second: how far the hands are from each spot). Details at the top of `app/HolsterFile.cs`.

## Virus scanners may flag this download

We asked about 74 virus scanners about this download (version v1.4, asked 2026-12-26). Most find nothing, and neither does Windows' own scanner. These flag it as possibly not safe:

- `HolsterZones-v1.4.zip`: Bkav: W32.Malware.EF3FAF2D; Kingsoft: malware.kb.c.945; Malwarebytes: MachineLearning/Anomalous.96%; Sophos: ML/PE-A

Every label above is a general one, a guess from the file's shape, not the name of one particular known virus. Small, new programs without a paid maker's certificate get such labels, and so do tools that reach into a running game. We do not pay for a certificate, so this will likely stay.

What you can do:

- Read the source in this repository; the download is built from it.
- Ask the scanners yourself: look the file's fingerprint (SHA-256) up at virustotal.com.
- A newer version is a new file and can get other answers than the ones above.
- If your own virus scanner stops it, do not switch the scanner off for us. Open an issue here instead.

Fingerprint of `HolsterZones-v1.4.zip`: `782f2dc48efd1c8f2cb7fa0d5cc4b18db6465d10b17e63045156a6f047c8b383`

## Credits

The knife, medicine and ammo holsters are Andyalpa's, from the RE8 VR work this mod builds on; the quick-slot spots are
Visceral RE8's own. The window parts (sliders, skin, controller buttons) are shared with Grip Zones and Hand Poser. If you
should be credited here and are not, please open an issue.

MIT licence.

## The SITTING switch from outside the window (2026-11-23)

A session with nobody at the mouse writes `reframework/data/visceral_re8/holster_remote.json` in the game folder: `{"seq": 3, "sitting": false, "fwd": 0.30}` (a new `seq` each time; `fwd` in metres is optional). The window sets its switch as if it had been clicked and answers in `holster_remote_done.json`. `[verified-live 2026-11-23, n=1: switched off, the game file followed]`
