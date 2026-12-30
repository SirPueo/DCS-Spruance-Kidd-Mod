# DCS Spruance and Kidd Classes
## Introduction
This mod adds fifteen AI warships to DCS World, all built on the Spruance hull: the Spruance class destroyers from 1975 to today, the Kidd class guided missile destroyers, Taiwan's Kee Lung class, and the Kouroosh class cruisers that Iran ordered but never received.

You place these ships in the Mission Editor like any other ship. **They are AI only and can't be controlled by players.**

**Current version: 0.1.23**

<img width="800" alt="John Young launching a Tomahawk from the Mk 41 launcher in DCS" src="images/john-young-tomahawk-launch.jpg" />

*John Young launches a Tomahawk from the Mk 41 launcher. The pictures on this page are from DCS unless they are marked as renders.*

## AI Usage Disclosure
Parts of this mod were made with generative AI. I used Claude, an AI model made by Anthropic, for all versions.

**Made by me (SirPueo):**
- The original 3D models of the hull, superstructure, stacks, doors, anchors, Mk 45 gun, Mk 29 Sea Sparrow launcher, Mk 141 Harpoon launcher, propellers and captain's gig
- The original sensor file for the SPS-40 and SPS-55 radars
- The direction of the mod, including which ships and features to add and what to correct
- Testing in DCS World. Claude cannot run DCS, so it only checked files and rendered previews outside the game.

**Made with Claude, at my direction:**
- **3D models:** the masts, radars, Mk 26, Mk 41 and Tomahawk box launchers, Phalanx, RAM, ASROC, boats other than the gig, hangar versions, deck fittings and damaged shapes, plus corrections to my own models
- **Textures and liveries**
- **Unit files:** the weapon, radar, damage and light settings
- **Test missions**
- **Documentation:** the PDF ship guide and this readme

Claude worked from Michael C. Potter's book *Electronic Greyhounds*, US Navy publications and dated photos. Where nothing was available it filled in the gaps, so treat small fittings as representative and not as accurate copies. `Database/db_ships.lua` marks which numbers are guesses.

## Features
- 15 ships with their own weapons, radars and masts
- 187 liveries: numbers and names for every hull, black or gray masts by period, and two generic liveries for each ship with no flag, number or name
- Guns, launchers and tracking radars that turn to their targets, with firing arcs that keep them from shooting through the ship
- Rotating search radars and propellers
- Damage by section, with scorch marks, holes, bent guns and collapsing masts
- Navigation, flight deck and hangar lights, and a glide slope light for helicopters
- Radar warning symbols on the F-16C and F/A-18C
- A 23-page PDF ship guide and 11 test missions on the free Caucasus map

## Install
1. Download `SpruanceKidd_AI_v0.1.23.zip` (188 MB) from the [Releases page](https://github.com/SirPueo/DCS-Spruance-Kidd-Mod/releases).
2. Close DCS. If you have an older version, delete its `SpruanceKidd` folder from `Mods\tech` first. Do not copy over it.
3. Extract the zip into **C:\Users\Username\Saved Games\DCS**. The `Mods` and `Missions` folders merge with the ones already there.
4. Check that this file exists: **C:\Users\Username\Saved Games\DCS\Mods\tech\SpruanceKidd\entry.lua**
5. Start DCS. The ships are in the Mission Editor under Ship, for every country.

The mod takes about 590 MB on disk. The PDF ship guide is in the `SpruanceKidd` folder and on the Releases page.

## Ship Overview
| Name in the Mission Editor | Background | Air search radar | Weapons that work in DCS |
| --- | --- | --- | --- |
| DD Spruance class (1975, as built) | Real | SPS-40 | 2 Mk 45 guns, 8 Sea Sparrow |
| DD Spruance class (1983, Harpoon and Phalanx) | Real | SPS-40 | Adds 8 Harpoon, 2 Phalanx |
| DD Spruance class (Tomahawk box launchers) | Real | SPS-40 | As 1983, plus 8 Tomahawk |
| DD Spruance class (Mk 41 VLS, one Seahawk) | Real | SPS-40 | As 1983, plus 45 Tomahawk |
| DD Spruance class (Mk 41 VLS, wide hangar) | Real | SPS-40 | As 1983, plus 45 Tomahawk |
| DD Spruance class (Mk 41 VLS and RAM, one Seahawk) | Real | SPS-40 | As the VLS ship, plus 21 RAM |
| DD Spruance class (Mk 41 VLS and RAM, wide hangar) | Real | SPS-40 | As the VLS ship, plus 21 RAM |
| DD Arthur W. Radford (enclosed mast) | Real | SPS-40, inside the mast | As the VLS ship |
| DD Hayler (SPS-49 radar) | Real | SPS-49 | As the VLS ship |
| EDD Paul F. Foster (Self Defense Test Ship) | Real | SPS-48E, SPS-49 | 8 Sea Sparrow only |
| CG Kouroosh class (Iran, as ordered) | Ordered, never delivered | SPS-48C | 2 Mk 45 guns, 60 SM-1 |
| DDG Kidd class (1981, as commissioned) | Real | SPS-48C | 2 Mk 45 guns, 52 SM-1, 8 Harpoon, 2 Phalanx |
| DDG Kidd class (New Threat Upgrade) | Real | SPS-48E, SPS-49 | 2 Mk 45 guns, 52 SM-2, 8 Harpoon, 2 Phalanx |
| DDG Kee Lung class (Taiwan) | Real | SPS-48E, SPS-49 | 2 Mk 45 guns, 68 SM-2, 8 Harpoon, 2 Phalanx |
| CG Kouroosh class (fictional 1988 refit) | Fictional | SPS-48C | 2 Mk 45 guns, 60 SM-1, 8 Harpoon, 2 Phalanx |

Every ship is 172 m long, makes 32.5 knots and has a landing spot for helicopters. The PDF guide has a page on each one with its history and tips for missions.

### Spruance Class
The first US Navy destroyers with gas turbine engines, built to hunt submarines alongside the carriers. The space left empty on the first ships was later filled with Harpoon, Phalanx, Tomahawk and RAM.

<img width="800" alt="Spruance as built in 1975" src="images/spruance-1975.jpg" />

*Spruance as built, in the rain*

<img width="800" alt="Comte de Grasse with a Seahawk on her flight deck" src="images/comte-de-grasse-helicopter.jpg" />

*Comte de Grasse with a Seahawk on her flight deck*

<img width="800" alt="Render of Comte de Grasse with Tomahawk box launchers" src="images/spruance-tomahawk.jpg" />

*Comte de Grasse with the armored Tomahawk boxes on each side of the ASROC launcher (render)*

<img width="800" alt="Elliot firing a RAM missile in DCS" src="images/elliot-ram-launch.jpg" />

*Elliot fires a RAM missile from the launcher on her stern*

**Arthur W. Radford** got a closed composite mast in 1997, with the radars inside.

<img width="800" alt="Arthur W. Radford with the enclosed mast" src="images/radford.jpg" />

**Paul F. Foster** is the last Spruance afloat and serves as the Navy's Self Defense Test Ship.

<img width="800" alt="Paul F. Foster as the Self Defense Test Ship" src="images/foster.jpg" />

<img width="800" alt="Paul F. Foster from astern" src="images/foster-stern.jpg" />

### Kouroosh Class
Iran ordered six air defense ships on the Spruance hull. Two were cancelled in 1976 and the other four in 1979, and the US Navy finished those four as the Kidd class. All six Iranian names are in the livery list. The 1988 refit is a what-if version with Harpoon and Phalanx.

<img width="800" alt="Nader, a Kouroosh class cruiser, as ordered by Iran" src="images/kouroosh.jpg" />

*Nader, as ordered by Iran. The US Navy finished this ship as USS Scott.*

### Kidd Class
The four ships that Iran cancelled, finished for the US Navy. The New Threat Upgrade brought SM-2 and new radars.

<img width="800" alt="Kidd after the New Threat Upgrade" src="images/kidd-ntu.jpg" />

*Kidd after the New Threat Upgrade*

<img width="800" alt="Kidd launching an SM-2" src="images/kidd-sm2-launch.jpg" />

*Kidd launches an SM-2*

<img width="800" alt="Kidd after dark with her navigation lights on" src="images/kidd-night.jpg" />

*Navigation lights after dark (picture brightened)*

<img width="800" alt="Render of Kidd as commissioned in 1981" src="images/kidd-1981.jpg" />

*Kidd as commissioned in 1981 (render)*

### Kee Lung Class
The same four Kidds in Taiwan's navy, with 68 SM-2.

<img width="800" alt="Render of Kee Lung" src="images/kee-lung.jpg" />

*Kee Lung (render)*

DCS has no Taiwan, so place these ships under the USA or CJTF Blue.

### Damage
Each ship is divided into 14 to 20 parts. Hits leave marks on the part that was hit, and a weapon should be lost with the part it stands on. From about 60% damage, holes open in the plating, guns and launchers bend, and the masts give way.

<img width="800" alt="Hayler on fire with a hole in her hull" src="images/damage.jpg" />

*Hayler on fire, with a hole torn in her hull*

## Measured in DCS
Distance at the first launch against an unarmed An-26 flying straight at the ship:

| Missile | Target at 1,500 m | Target at 200 m |
| --- | --- | --- |
| SM-2 (Kidd, New Threat Upgrade) | 20 nmi | 16 nmi |
| SM-1 (Kidd 1981, Kouroosh) | 19 nmi | 15 nmi |
| Sea Sparrow (Spruance) | About 3 nmi | Not measured |

On the F-16C and F/A-18C radar warning receivers, the ships with an SPS-40 show as 40, and all the others are set to show as 49. The F-4E showed U in tests.

## Test Missions
The missions are in **C:\Users\Username\Saved Games\DCS\Missions**. Start one and press F2 to go from unit to unit.

| Mission | What it shows |
| --- | --- |
| Spruance test 1 | All fifteen ships together |
| Spruance test 2 and 5 | Air defense, and Standard missiles at long range |
| Spruance test 3 and 4 | Harpoon and guns, Tomahawk |
| Spruance test 6 and 7 | Aiming in all directions |
| Spruance test 8 and 9 | Launch range, low targets |
| Spruance test 10 | Damage to a part you choose in the F10 menu |
| Spruance test 11 | Lights at night |

## DCS-isms
- Sea Sparrow waits until about 3 nmi to fire. DCS's Forrestal and Stennis do the same.
- All lights share one switch, so the flight deck is lit whenever the navigation lights are.
- DCS decides how a ship burns and sinks.

## Missing Features
- ASROC and torpedoes are models only. DCS has no ASROC for ships.
- The 25 mm and .50 caliber guns, chaff launchers, jammers and satellite dishes do nothing or are left out.
- Missiles appear on the Mk 26 rails without coming up through the hatches.
- No sounds of its own

## References and Credits
- Michael C. Potter, *Electronic Greyhounds: The Spruance-Class Destroyers* (Naval Institute Press, 1995)
- Naval History and Heritage Command and Naval Sea Systems Command
- Dated photos on Wikimedia Commons, used as reference
- [DCS-lua-datamine](https://github.com/Quaggles/dcs-lua-datamine) and the DCS ship mod template by TeTeT and Joey45, read for structure

`LICENSES.txt` in the mod has the full list. The models were exported with Eagle Dynamics' Blender exporter, whose license allows non-commercial use only.

This is a free fan project, not connected to Eagle Dynamics, the US Navy or any other navy.
