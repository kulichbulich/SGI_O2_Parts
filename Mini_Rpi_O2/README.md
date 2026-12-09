# Mini Rpi O2 – a 0.4-scale SGI O2 case for the Raspberry Pi 5

A 3D-printable replica of the SGI O2 ("moose") case at 40 % of the original size. It houses a Raspberry Pi 5.
The outer shape comes from the smoothed 3D scan of the original plastic parts in this repository (see the [main README](../README.md)).
For printing, the walls are thickened inward (the case to about 3 mm, the lid to 2.75 mm), so the outer shape and size stay unchanged.

Assembled size: about 99 × 121 × 128 mm (width × depth × height).

## Renders

Rendered in Blender (Cycles) from the STEP files in this folder.

| | |
|:-:|:-:|
| <img src="renders/01_front_3q.png" width="420"><br>Front view | <img src="renders/02_back_3q.png" width="420"><br>Back: Ethernet, 4× USB, HDMI and the honeycomb vent |
| <img src="renders/03_exploded.png" width="315"><br>Exploded view: lid, case, back plate, base with the Raspberry Pi 5 | <img src="renders/04_base_rpi.png" width="420"><br>Base with the Raspberry Pi 5 holder and the back plate |
| <img src="renders/05_backplate_inside.png" width="420"><br>Back plate from the inside, with the HDMI holder | <img src="renders/06_parts.png" width="420"><br>Printed parts: base with the holder, case, lid, back plate |
| <img src="renders/07_holder_exploded.png" width="315"><br>Raspberry Pi 5 holder (grey) lifted off the base | <img src="renders/09_holder.png" width="420"><br>Raspberry Pi 5 holder: standoffs and screw holes for the board |
| <img src="renders/08_base_bottom.png" width="420"><br>Underside of the base: four counterbored holes for the holder screws | |

## Photos of the print

| | |
|:-:|:-:|
| <img src="Images/IMG_0573.JPEG" width="420"><br>Next to the original SGI O2 | <img src="Images/IMG_0617.JPEG" width="420"><br>Printed case, front |
| <img src="Images/IMG_0616.JPEG" width="420"><br>Side view with the handle opening | <img src="Images/IMG_0620.JPEG" width="420"><br>Back: ports of the Raspberry Pi 5, HDMI socket, power cable through the notch in the back plate |
| <img src="Images/IMG_0621.JPEG" width="315"><br>Lid from above | <img src="Images/IMG_0622.JPEG" width="315"><br>Lid removed: the Raspberry Pi 5 on its holder, HDMI ribbon cable |
| <img src="Images/IMG_0623.JPEG" width="420"><br>Underside of the lid with its rear latch | <img src="Images/IMG_0317.JPEG" width="420"><br>Early test fit (November 2026): base, Raspberry Pi 5 and back plate |

## Files

All files are in millimetres, in one shared coordinate frame (z up, front = −y), so they load already assembled.

| File | Part |
|---|---|
| `moosehead_case_complete_s04.step` | Case, CD-ROM flap, CD button and the front button strip, merged into one solid (blue in the photos). No logo recess. |
| `moosehead_Top_smooth_s04.step` | Lid. |
| `moosehead_Base_smooth_universal_s04.step` | Base with the grooves for the back plate and four holes for screwing the holder on from below. |
| `moosehead_Base_smooth_holder_RPI5_s04.step` | Raspberry Pi 5 holder, a separate part. |
| `moosehead_Base_smooth_holder_RPI5_s04.FCStd` | Raspberry Pi 5 holder as a parametric FreeCAD 1.1 model. |
| `moosehead_Base_smooth_holder_RPI5_s04.sc` | Raspberry Pi 5 holder as a parametric SolidCraft model. |
| `moosehead_backplate_s04.step` | Back plate. |
| `moosehead_backplate_s04.FCStd` | Back plate as a parametric FreeCAD 1.1 model. |
| `moosehead_backplate_s04.sc` | Back plate as a parametric SolidCraft model. |

The case and base STEP files are large (83–97 MB) because their inner surfaces consist of many small planar faces.
The Raspberry Pi 5 model in the renders is not included.

## Raspberry Pi 5 holder

The holder is a separate part, so the same base can carry another board with a different holder.
It is a vertical 3 mm plate with four standoffs for the Raspberry Pi 5 on one side and three triangular wedges on the other side.
Its bottom is flat and sits on the floor of the base.
At the back it fits into the groove of the base with 0.2 mm clearance, and a boss there takes the two screws of the back plate.

The holder is screwed to the base from below with four M2.5 self-tapping screws, 10–12 mm long.
The base has four 2.8 mm holes with 5.2 × 2 mm counterbores in its underside.
The holder has four 2.2 mm pilot holes, 10 mm deep: three under the wedges and one in the boss.
The Raspberry Pi 5 is held by four M2.5 self-tapping screws in the standoffs.

The FreeCAD and SolidCraft models describe the same solid and use the same 39 named parameters, for example the board position (`PCB_X`), the mounting-hole pattern of the board (`RPI_HOLE_*`), the standoff length (`STAND_H`), the plate thickness (`PLATE_T`) and the screw holes from below (`MOUNT_*`).
In the FreeCAD model they are in the `Params` spreadsheet.
The base itself is not parametric: if you move the `MOUNT_*` holes, drill matching holes in the base.

## Back plate

The back plate slides down into the grooves of the base and is held by two screws into the Raspberry Pi holder.
It has:

- openings for Ethernet and the two USB stacks of the Raspberry Pi 5;
- an opening for an HDMI socket with a holder on the inside;
- a honeycomb vent;
- two screw holes;
- a notch at the bottom for the power cable.

The FreeCAD and SolidCraft models describe the same solid.
In the FreeCAD model every dimension is a named parameter in the `Params` spreadsheet, and the fully constrained sketches follow these parameters.
Change a value there and recompute, for example the number of honeycomb rows and columns or the position and size of the HDMI holder.
The SolidCraft model uses the same parameter names for the wall outline, the port openings, the screw holes and the honeycomb.

## Assembly

1. Screw the holder to the base from below with four screws.
2. Screw the Raspberry Pi 5 onto the standoffs of the holder.
3. Slide the back plate down into the grooves of the base and screw it to the holder.
4. Put the case over the base from above.
5. Put the lid on.

The back plate has 0.2 mm clearance in its grooves, and the lid has about 0.15 mm clearance at its rim.
