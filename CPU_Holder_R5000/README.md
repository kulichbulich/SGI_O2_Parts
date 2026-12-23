# SGI O2 R5000 CPU module holder

A 3D-printable replacement for the plastic frame that holds the R5000 CPU module in the SGI O2 (original part 050-0147-001).
The original frame broke: a piece of the long rail next to the module connectors snapped off.

The new holder follows the original shape and mounting points.
It was measured from photos and with a caliper, and it prints as two parts that snap together.
It is a parametric SolidCraft project, so it can be edited and adjusted.

## Photos

| | | |
|:-:|:-:|:-:|
| <a href="images/preview_original.JPEG"><img src="images/preview_original.JPEG" width="280"></a><br>Original holder with the broken rail (the broken piece lies at the bottom) | <a href="images/preview1.jpg"><img src="images/preview1.jpg" width="280"></a><br>Printed parts: top part (left), bottom part (right) | <a href="images/preview_solidcraft.jpeg"><img src="images/preview_solidcraft.jpeg" width="280"></a><br>Model in SolidCraft: bottom part (blue), top part (black) |
| <a href="images/preview2.jpg"><img src="images/preview2.jpg" width="280"></a><br>CPU module in the printed holder on the O2 system board | <a href="images/preview3.JPEG"><img src="images/preview3.JPEG" width="280"></a><br>Same, side view | <a href="images/preview4.JPEG"><img src="images/preview4.JPEG" width="280"></a><br>Fit check under the O2 sheet-metal frame |

## Files

All files are in [`solidcraft/`](solidcraft/). Units are millimetres.

| File | Content |
| --- | --- |
| `CPU_R5000_Holder_v18.sc` | Parametric SolidCraft project with both parts: 127 named parameters, 72 fully constrained sketches |
| `CPU_R5000_Holder_v18_top_print.step` | Top part in print orientation: 138.0 × 72.5 × 19.0 mm, 7 364 mm³ (about 9.5 g of PETG) |
| `CPU_R5000_Holder_v18_bottom_print.step` | Bottom part in print orientation (upside down): 154.2 × 71.0 × 19.4 mm, 10 526 mm³ (about 13.6 g of PETG) |

## Design

The holder is split into two parts:

- **Bottom part:** the frame rails with the board groove and the teeth under the board, the round screw boss, the square screw tower and the two locating pins.
- **Top part:** the ledge over the board edge, the ribbed box at the square end and the crossbar over the module between the two heatsinks.

How the parts fit:

- The top part sits inside the walls of the bottom part with 0.15 mm clearance.
- 12 snap latches hold them together: 4 on each long side and 2 on each short side.
- The latches have a 45° back face, so the parts can be pulled apart again.

How the module fits:

- The module board is 118 × 63.5 × 1.6 mm.
- The board groove has 0.6 mm extra clearance on each edge and 0.6 mm extra in thickness, so the board slides in without force.

How the holder mounts in the O2:

- It uses the two original screw positions and two locating pins of 3.2 × 6 mm.
- The screw holes are 137.43 mm apart. In v18 the round boss, with its screw hole and pin, sits 1 mm further from the frame than in v17 (136.4 mm).
- The screw holes are Ø 4 mm over a length of 3 mm.
- Above each hole there is a Ø 7 mm channel for the screw head, with a Ø 7.8 mm counterbore.
- The height from the face of the screw bosses to the top of the crossbar is 33 mm.

The frame walls are 1 mm thicker on the outside than on the original, so they are at least 2 mm thick.
The board position and the square-end screw hole are the same as on the original.

## Printing

The holder was designed for a Bambu Lab A1 mini (bed 180 × 180 mm) and PETG.
The STEP files are already in print orientation.

- **Top part:** prints upright.
  - The largest overhang is the 51 mm bridge under the crossbar.
  - The walls of the box start 1 mm above the bed on a hidden 52 mm² contact face, which needs a small support.
  - The ceiling of the pocket that fits over the bottom part's core is a short bridge, hidden after assembly.
- **Bottom part:** prints upside down.
  - The main overhangs are the undersides of the teeth inside the board groove and the contact face under the box. Both are hidden when the holder is assembled.
  - The step from each Ø 7.8 mm counterbore to the Ø 4 mm screw hole is printed as two 0.2 mm bridging layers (first a slot, then a square). It needs no support, and the hole stays open.

## Editing in SolidCraft

Open `CPU_R5000_Holder_v18.sc` in SolidCraft and change values in the parameter table; both parts rebuild.
The parameter comments are in Czech.
The most useful parameters:

| Parameter | Value | Meaning |
| --- | --- | --- |
| `GROOVE_CLR` | 0.6 | Extra clearance of the board groove at each board edge |
| `PCB_TCLR` | 0.6 | Extra clearance for the board thickness |
| `SNAP_CLR` | 0.15 | Side clearance between the top and bottom part |
| `BARB_L`, `BARB_D` | 8, 0.5 | Length and height of a snap-latch tooth |
| `WALL_ADD` | 1 | Extra wall thickness on the outside of the frame |
| `FRAME_ADD_H` | 1 | Extra frame height of both parts |
| `HOLE_D` | 4 | Screw hole diameter |
| `SCREW_GRIP` | 3 | Length of the screw hole below the head seat |
| `ACCESS_D`, `CBORE_D` | 7, 7.8 | Screw head channel and counterbore diameter |
| `HOLE_PITCH` | 137.43 | Distance between the two screw holes |
| `TOTAL_H` | 33 | Height from the boss faces to the top of the crossbar |
| `LAYER_H` | 0.2 | Print layer height, used for the bridging layers under the screw heads |

## Checks

- The STEP files of both parts are valid solids in FreeCAD 26.3.
- The top and bottom parts do not overlap.
- The model does not collide with a model of the CPU module. The smallest clearance is 0.10 mm, at the board.
- The project rebuilds without errors after changes of several parameters.
