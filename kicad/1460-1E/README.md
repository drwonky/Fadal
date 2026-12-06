# 1460-1E — Fadal 128+384K Memory Expansion

KiCad design (schematic and PCB) for the 1460-1E 128+384K memory expansion
board for Fadal CNC controls. It replaces the 1460-0 and 1460-1 rev B boards.
The board carries an AS6C4008 512K×8 SRAM backed by a lithium AA cell and a
1 F supercapacitor, with 74LS244 bus buffers. A DIP switch selects whether the
board is used with a 1400-1 (down) or 1400-2 (up) processor card.

![1460-1E 3D render](1460-1E_angle.jpg)

## Contents

| File | Description |
|------|-------------|
| `1460-1E.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad 6 project, schematic and board |
| `1460-1E.kicad_wks` | Drawing sheet (title block with author, copyright and license) |
| `1460-1E.pdf` | Schematic, plotted from the current design |
| `production/gerber.zip` | Gerber and Excellon drill files |
| `production/bom.csv` | Bill of materials |
| `production/positions.csv` | Component placement |
| `1460-1E_top.jpg`, `1460-1E_bottom.jpg`, `1460-1E_angle.jpg` | 3D renders of the board |

All symbols and footprints are embedded in the schematic and board files, so
no external libraries are required to open the project.

### 3D models

Two parts use vendor STEP models that are **not included** in this repository,
because their licenses do not clearly permit redistribution. Everything else
uses the standard KiCad 3D library. Without these two files the project still
opens, plots and fabricates normally; only BT1 and C1 are missing from the 3D
viewer.

The board looks for them in a `3d/` folder next to the project file
(`${KIPRJMOD}/3d/`). That folder is listed in `.gitignore`, so files you put
there are never committed.

| Ref | Part | File name expected | SHA-256 of the file used in this design |
|-----|------|--------------------|-----------------------------------------|
| BT1 | ICR 14500 (AA-size) lithium cell | `3d/ICR 14500.stp` | `5a83ab894e8ae47ffcb77e9789b758fd2bbdc6d084eac1507c063c609fd3e70e` |
| C1 | Eaton KVR-5R0C105-R supercapacitor (1 F, 5.0 V) | `3d/KVR-5R0C105-R.stp` | `3226ea93578d18c729ce2c1a90a6879a95f9dd39b37eaa8d48bce09f3a0ee901` |

#### BT1: ICR 14500 battery (GrabCAD)

1. Sign in to GrabCAD (a free account is required to download) and open the
   community model "14500 battery":
   <https://grabcad.com/library/14500-battery-1>. If the link has moved,
   search the GrabCAD Library for `14500 battery`.
2. Download the model. You will get `14500-battery-1.snapshot.2.zip`
   containing `ICR 14500.stp` and a preview image.
3. Copy `ICR 14500.stp` into `3d/`, keeping the space in the name.

The model is used under GrabCAD's terms, which limit it to your own
non-commercial use. Do not commit it to a public repository.

#### C1: Eaton KVR-5R0C105-R supercapacitor (SamacSys / Eaton)

1. Search for `KVR-5R0C105-R` on Component Search Engine
   (<https://componentsearchengine.com>, free account required; SamacSys part
   ID 17441046). You can also use the "ECAD model" link on the part's page at
   Mouser or another distributor that uses SamacSys / Library Loader.
2. Download the 3D model. You will get `LIB_KVR-5R0C105-R.zip` containing
   `KVR-5R0C105-R/3D/KVR-5R0C105-R.stp`.
3. Copy `KVR-5R0C105-R.stp` into `3d/`.

If SamacSys does not have it, request the model from Eaton through the
product page:
<https://www.eaton.com/ca/en-gb/skuPage.KVR-5R0C105-R.html>.

#### Checking and substituting

From this directory, `sha256sum 3d/*.stp` should print the hashes above. A
different revision of either model will usually still work, but may need its
position adjusted in the footprint's 3D Models tab. The design uses these
placements:

- BT1: offset (53, 0, 7) mm, rotation (0, -90, 180)
- C1: offset (2.54, 0, 0) mm, no rotation

Any other STEP model with the same file name will also be picked up, for
example one you draw yourself from the datasheet dimensions.

## License

Copyright (C) 2023 Perry Harrington (EFormance Engineering)

The contents of this directory are licensed under the **GNU General Public
License, version 2 only** (GPL-2.0-only). You may not redistribute or modify
them under any later version of the GPL. See [LICENSE](LICENSE) for the full
text.

This license applies to this directory only and supersedes the MIT license at
the root of this repository for these files.

SPDX-License-Identifier: GPL-2.0-only
