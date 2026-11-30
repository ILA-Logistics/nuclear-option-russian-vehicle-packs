# Russian Packs for Nuclear Option

Two standalone BepInEx mod packs that add Russian jets and helicopters to Nuclear Option. Install either one, or both. They share no files, so they won't conflict.

**Latest release: [v1.1](https://github.com/ILA-Logistics/nuclear-option-russian-vehicle-packs/releases/tag/v1.1)**

> **Beta, untested in game.** Back up your `BepInEx/plugins` and `BepInEx/config` folders before installing.

## What's new in v1.1
- **Added the Ka-52 Alligator** to the helos pack: coaxial rotors with cyclic, animated retractable gear, 6 stub-wing stations, and the base gun as its side cannon.
- **Added the Mi-28N Havoc** to the helos pack: main-rotor cyclic, fixed gear (as on the real aircraft), 4 stub-wing stations, and a chin turret that follows the gun's aim (it can be turned off in the cfg).
- **Su-37 spawn collision fixed:** stations 4/7 moved under the nacelles so stores no longer clip the main gear.
- **Su-27:** stations 4/7 moved inboard so the fuel tanks clear the main gear.
- All other aircraft are unchanged from v1.0.

## Downloads

| File | Size | Contents |
|---|---|---|
| `ru-jets-pack-v1.1.zip` | 59.6 MB | 8 jets, install guide, licences |
| `ru-helos-pack-v1.1.zip` | 51.4 MB | 6 helicopters, install guide, licences |
| `SHA256SUMS.txt` | 177 B | Checksums for both zips |

## Aircraft

### Jets pack
| Aircraft | Surfaces | Gear | Stations | FCS |
|---|---|---|---|---|
| **Su-27 Flanker** | 6 parts (tailerons, flaperons, rudders) | animated | 10 | Revoker FCS 1.8.6 |
| **MiG-29 Fulcrum** | 8 parts | animated | 7 | Revoker FCS 1.8.6 |
| **Su-25 Frogfoot** | 9 parts | animated | 10 | — |
| **T-50 PAK FA (Su-57 prototype)** | 10 parts | animated | 10 | Revoker FCS 1.8.6 |
| **MiG-31 Foxhound** | 7 parts | animated | 8 | Revoker FCS 1.8.6 |
| **Su-34 Fullback** | 4 parts | synthetic swing | 12 | Revoker FCS 1.8.6 |
| **MiG-23 MLD Flogger** | 5 parts | synthetic swing | 5 | Revoker FCS 1.8.6 |
| **Su-37 Terminator** | 8 parts (including canards) | animated | 10 | Revoker FCS 1.8.6 |

### Helos pack
| Aircraft | Surfaces | Gear | Stations | FCS |
|---|---|---|---|---|
| **Mi-8 Hip** | 8° cyclic disc tilt | fixed | 6 (outriggers) | — |
| **Mi-24 Hind** | 8° cyclic disc tilt | animated | 6 | — |
| **Ka-50 Black Shark** | 8° cyclic disc tilt (2 coaxial rotors) | animated | 4 | — |
| **Ka-27 Helix** | 8° cyclic disc tilt (2 coaxial rotors) | fixed | — | — |
| **Ka-52 Alligator** (new in v1.1) | 8° cyclic disc tilt (2 coaxial rotors) | animated (retractable) | 6 | — |
| **Mi-28N Havoc** (new in v1.1) | 8° cyclic disc tilt | fixed | 4 + chin turret | — |

## Install
1. Close the game. You need **BepInEx 5** installed.
2. Unzip the pack and copy every `.dll` from its `plugins/` folder into `Nuclear Option/BepInEx/plugins/`.
3. Start the game. Everyone in a multiplayer session needs the same DLLs.

Unit details and settings are in `README.md` inside each zip. Each aircraft writes `BepInEx/config/ila.nuclearoption.<unit>.cfg` (FCS jets also write `ila.nuclearoption.<unit>.fcs.cfg`).

## Changelog
- **v1.1:** Added the Ka-52 Alligator and Mi-28N Havoc. Su-37 spawn collision fixed and Su-27 tank clearance fixed (stations 4/7 moved).
- **v1.0:** First public release. Eight jets (Su-27, MiG-29, Su-25, T-50/Su-57 prototype, MiG-31, Su-34, MiG-23 MLD, Su-37) and four helicopters (Mi-8, Mi-24, Ka-50, Ka-27). Control surfaces, gear and stations as listed above. Advanced FCS kit compiled into each fighter jet's own plugin DLL.

---

## Credits
Models are open-licensed community models. Each zip includes the licence texts in `licenses/<unit>/`. GPL model sources are in each zip's `source/` folder.
- **Su-27 Flanker:** Su-27 for FlightGear (FGUK Hangar), by Lee Elliott, StuartC and VooDoo ([FGMEMBERS/SU-27](https://github.com/FGMEMBERS/SU-27)), GPL-2.0
- **MiG-29 Fulcrum:** MiG-29 9-12 Fulcrum-A for FlightGear, by Gary R. Neely "Buckaroo", based on Detlef Faber's MiG-29 ([FGMEMBERS/MiG-29](https://github.com/FGMEMBERS/MiG-29)), GPL-2.0
- **Su-25 Frogfoot:** Su-25 for FlightGear, by Petar Jedvaj, Stuart Cassie, Raptor and Gary Brown ([FGMEMBERS/Su-25](https://github.com/FGMEMBERS/Su-25)), GPL-3.0
- **T-50 PAK FA (Su-57 prototype):** T-50 PAK FA for FlightGear, by Petar Jedvaj (3D model) and Ummon Karpe (flight model) ([FGMEMBERS/T-50](https://github.com/FGMEMBERS/T-50)), GPL-3.0
- **MiG-31 Foxhound:** MiG-31 Foxhound for FlightGear, by Charles Ingels ([FGMEMBERS/mig31-foxhound](https://github.com/FGMEMBERS/mig31-foxhound)), GPL-2.0
- **Su-34 Fullback:** Su-34 by manilov.ap ([Sketchfab](https://sketchfab.com/3d-models/su34-1c94f436be51453fa598e9eab50eb0a7)), CC BY 4.0
- **MiG-23 MLD Flogger:** Mig-23 MLD by Tim Samedov ([Sketchfab](https://sketchfab.com/3d-models/mig-23-mld-7a13c91f07e042a685b4d265644fdc06)), CC BY 4.0
- **Su-37 Terminator:** Su-37 for FlightGear (FGUK Hangar), by Lee Elliott, StuartC, PipK and VooDoo ([FGMEMBERS/SU-37](https://github.com/FGMEMBERS/SU-37)), GPL-2.0
- **Mi-8 Hip:** Mi8 by manilov.ap ([Sketchfab](https://sketchfab.com/3d-models/mi8-1bc2f674ad8345648710f16df847599a)), CC BY 4.0
- **Mi-24 Hind:** Mil Mi-24 for FlightGear, by BARANGER Emmanuel (3D/FDM), Zel (FDM) and Raptor (guns system) ([FGMEMBERS/Mil-Mi-24](https://github.com/FGMEMBERS/Mil-Mi-24)), GPL-2.0
- **Ka-50 Black Shark:** Kamov Ka-50 for FlightGear, by BARANGER Emmanuel (3D) ([FGMEMBERS/Ka-50](https://github.com/FGMEMBERS/Ka-50)), GPL-2.0
- **Ka-27 Helix:** Kamov Ka-27 Soviet Military Helicopter by MaX3Dd ([Sketchfab](https://sketchfab.com/3d-models/kamov-ka-27-soviet-military-helicopter-054f00ec16eb4f1d94cd1b65324107d6)), CC BY 4.0
- **Ka-52 Alligator:** Ka-52 Alligator - Animated, Re-textured Remix by xFORTUNAx ([Sketchfab](https://sketchfab.com/3d-models/ka-52-alligator-animated-re-textured-remix-823c5bc6161e47dfb987c9ef0256d52d)), a remix of maddex88's Ka-52, both CC BY 4.0
- **Mi-28N Havoc:** Mi-28N Havoc by Rukh3D ([Sketchfab](https://sketchfab.com/3d-models/mi-28n-havoc-3e80c95bbadf46abbafba9d9a08afc68)), CC BY 4.0
- **Advanced FCS kit** for Nuclear Option fixed-wing aircraft, by duythinh2022-ui: https://github.com/duythinh2022-ui/Advanced-FCS-kit-for-Nuclear-Options-fixed-wings-Aircraft.- Licensed under PolyForm Noncommercial 1.0.0. These packs are free.
  Required Notice: Copyright (c) 2026 duythinh2022-ui (https://github.com/duythinh2022-ui)

*Fan mod. Not affiliated with the Russian military, any unit shown, Shockfront Studios, or the Nuclear Option developers.*
