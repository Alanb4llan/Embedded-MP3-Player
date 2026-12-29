# Embedded MP3 Player

A credit-card-sized MP3 player that snaps onto the back of a MagSafe phone. It plays music from a sealed microSD card to wired USB-C earphones, and it has its own battery, screen and thumbwheel.

> **Not built or tested yet.** The design has only been checked on a computer. The battery and charging circuit must be checked by a qualified person before anything is ordered or built.

![The case, front and back](newest_mp3_v5_4/images/case.png)

## What's inside

| Part | What it does |
|---|---|
| ESP32-S3-WROOM-1 (N16R8) | The computer: reads the music and sends digital sound over USB |
| 1.3" OLED (SH1107) | Shows what is playing |
| Thumbwheel (XKB TM-2011) | Tilt up or down, press to turn on and to play or pause, hold for 3 seconds to turn off |
| microSD card | Holds the music, sealed inside the case |
| 550 mAh LiPo battery | About 3 hours of music (estimate) |
| BQ21040 | Charges the battery over USB-C at 245 mA |
| MCP1640 | Makes 5 V for the earphones |
| RESET and BOOT buttons | On the board, only for loading software |

One USB-C port does both jobs: charging, or wired earphones. Never both at once.

**Earphones:** they need a built-in DAC, because the player sends digital sound. It is designed around Apple's USB-C EarPods. Bluetooth earphones such as AirPods don't work.

## The board

58 x 91 mm, 2 layers, **1.0 mm thick**. All parts sit on the front.

![The circuit board, front](newest_mp3_v5_4/images/board_front.png)

[See what each trace does, in colour](newest_mp3_v5_4/mp3_v5_4_trace_colors.png)

## Files

| Where | What |
|---|---|
| [`newest_mp3_v5_4/`](newest_mp3_v5_4/) | **The current version.** Open `mp3_v5_4.kicad_pro` in KiCad 10 |
| [`newest_mp3_v5_4/order/`](newest_mp3_v5_4/order/) | Factory files, parts list, assembly sheet and the schematic as a PDF. Start with [`READ_FIRST.txt`](newest_mp3_v5_4/order/READ_FIRST.txt) |
| [`newest_mp3_v5_4/3d_model/`](newest_mp3_v5_4/3d_model/) | The case with everything in it. `mp3_player.step` opens in Fusion, FreeCAD and most other CAD programs |
| [`mp3/`](mp3/) | The first schematic and board. Kept for history, don't build this one |
| [`footprint.pretty/`](footprint.pretty/) | Footprints for the first version |

## The case

63 x 96 x 11 mm, 3D-printed in PETG. Four M2 x 8 mm countersunk screws go in from the back, through the board and into brass inserts in the front shell.

## Status

- [x] Schematic and board: 0 errors in KiCad's checks (ERC and DRC)
- [x] Case fitted around the board in 3D
- [x] Power circuit simulated
- [ ] Battery and charging checked by a qualified person
- [ ] Software (not written yet; pin list and notes are in `READ_FIRST.txt`)
- [ ] First board built and tested
