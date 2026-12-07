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
| <img src="renders/05_backplate_inside.png" width="420"><br>Back plate from the inside, with the HDMI holder | <img src="renders/06_parts.png" width="420"><br>Printed parts: base, case, lid, back plate |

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
| `moosehead_Base_smooth_s04.step` | Base with the Raspberry Pi 5 holder and the grooves for the back plate. |
| `moosehead_base_buttons_smooth_s04.step` | Front button strip as a separate part. It is already included in `case_complete`. |
| `moosehead_backplate_s04.step` | Back plate. |
| `moosehead_backplate_s04.FCStd` | Back plate as a parametric FreeCAD 1.1 model. |
| `moosehead_backplate_s04.sc` | Back plate as a parametric SolidCraft model. |

The case and base STEP files are large (83–97 MB) because their inner surfaces consist of many small planar faces.
The Raspberry Pi 5 model in the renders is not included.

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

1. Screw the Raspberry Pi 5 onto the standoffs of the holder in the base.
2. Slide the back plate down into the grooves of the base and screw it to the holder.
3. Put the case over the base from above.
4. Put the lid on.

The back plate has 0.2 mm clearance in its grooves, and the lid has about 0.15 mm clearance at its rim.
