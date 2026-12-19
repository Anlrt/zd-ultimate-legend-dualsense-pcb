# ZD Ultimate Legend / DualSense 4P

Revision B for the custom four-post housing. The [stock board](../README.md) has three notches. Both versions use the same pinout, drill positions and routing.

![4P copper and exposed contacts](docs/pcb-copper.png)

Open [the 4P project](ZD-UL-DualSense-4P.kicad_pro) in KiCad 10. Keep the parent directory for the shared footprint and symbol libraries. Use the [4P manufacturing archive](ZD-UL-DualSense-4P-Gerber.zip) for this version only.

## Mechanical fit

- Single-sided FR-4, 26.00 mm diameter, 1.00 mm finished thickness, 35 µm copper. The nominal housing recess and board diameters match. Check the first article for fit.
- Four radial U-shaped notches at 45°, 135°, 225° and 315°. Each is 3.575 mm wide with a 1.7875 mm end radius. The arc centers sit on a 24.375 mm pitch circle, matching the post axes in Bottom housing.SLDPRT.
- Nominal clearance for 3.375 mm posts is 0.10 mm per side. The closest exposed copper is about 1.01 mm from a centered 4.00 mm screw head.
- Align the long side of the pogo array with the long side of the housing window. Check orientation before assembly. The four notches are symmetric.

See the [pin labels and silkscreen requirements](../README.md#reading-the-legend).

## SOLIDWORKS fit check

The housing project keeps `ZD-UL-DualSense-4P-Solid.SLDPRT` alongside `Bottom housing.SLDPRT`. The CAD files are maintained separately from this PCB repository. The board part is a single 1.00 mm solid with the four notches and 14 drilled holes. It has no external STEP reference. It omits copper, solder and the joystick, so use it to check the bare board fit only.

Prototype. Electrical rule checks and board-to-schematic comparison passed. Physical assembly remains untested.

Copyright 2026 Anlrt. [CERN-OHL-S-2.0](../LICENSE). See [NOTICE](../NOTICE).
