# ZD Ultimate Legend DualSense stick PCB

Single-sided KiCad PCB for mounting a DualSense-pinout stick in a ZD Ultimate Legend module housing. The PCB replaces the board inside the removable module and mates with the controller's eight pogo pins.

## Choose a board

Both revision B boards are 26 mm in diameter and 1 mm thick. They share the same pinout and routing. Choose the manufacturing archive that matches your housing.

| Housing | KiCad project | Gerber and drill files |
| --- | --- | --- |
| Stock, three notches | [Stock](Standard-Shape/ZD-UL-DualSense.kicad_pro) | [Stock ZIP](Standard-Shape/ZD-UL-DualSense-Gerber.zip) |
| Custom, four diagonal posts | [4P](Four-Post/ZD-UL-DualSense-4P.kicad_pro) | [4P ZIP](Four-Post/ZD-UL-DualSense-4P-Gerber.zip) |

The [4P fit guide](Four-Post/README.md) covers post spacing, screw clearance and the separate SOLIDWORKS part. The stock board is shown on the left and the 4P board on the right.

<img src="Standard-Shape/docs/pcb-copper.png" alt="Stock board with three notches" width="43%"> <img src="Four-Post/docs/pcb-copper.png" alt="4P board with four diagonal notches" width="43%">

**Revision B is a prototype.** KiCad ERC and DRC pass. Physical fit and operation in the controller have yet to be verified on a manufactured board.

## KiCad files

Open the project for your housing in KiCad 10. Each folder contains its own schematic, PCB layout, design rules and manufacturing archive. Keep both folders inside the repository so KiCad can find the shared ZD_UL.kicad_sym and ZD_UL.pretty libraries at the root.

![Schematic showing the eight pogo pads, the two stick axes, and the click switch](docs/schematic.png)

## Stock board fabrication

[Download the revision B Gerber and drill archive](Standard-Shape/ZD-UL-DualSense-Gerber.zip).

| Parameter | Specification |
| --- | --- |
| Substrate | Single-sided FR-4, 1.00 mm nominal, 35 µm copper |
| Outline | Ø26.00 mm, three open mounting notches |
| Track widths | 0.28 mm signals and switch, 0.40 mm supply |
| Minimum clearance | 0.20 mm between nets, 0.30 mm from the GND pour to other nets, 0.25 mm copper to edge |
| Ground | One connected F.Cu pour, 0.40 mm minimum fill width, 0.40 mm thermal spokes on soldered pads, solid connection to J1.8 |
| Through holes | 10 × Ø1.35 mm and 4 × Ø1.80 mm, all unplated |
| Copper | On the pogo-contact side, with zero vias and wire jumpers |
| Finish | Chemical tin on exposed copper |
| Mask and legend | Copper-side mask with exposed contacts. White silkscreen for the pin labels, frame, board name, revision and signature. |

The mechanical outline comes from Anlrt's caliper measurements of the stock PCB. The opposing notches are each 2.75 mm wide, with 21.30 mm measured between their bottoms. The third notch is 3.00 mm wide, with 23.45 mm measured from its bottom to the opposite board edge. The opposing notches are modeled symmetrically.

## Reading the legend

The rectangular frame marks the eight pogo contacts. Read the upper labels left to right with the dot at the upper right. GND is ground, VCC is sensor power, X and Y are the two axis signals, SW is the click switch, and NC marks unused contacts. The signature is printed in ink over the mask.

Confirm that the fabricator can print 0.57 mm text with 0.125 mm strokes. The narrowest gap between the frame and a mask opening is 0.125 mm.

## Assembly

Insert the stick from the side opposite the pogo contacts and solder its leads on the copper side. Before powering the first board, check lead fit and cap travel in the stock housing. Compare the pogo pad assignments against the stock module and check for a short between supply and ground.

Viewed from the pogo-contact side, with the wider notch at the bottom and the orientation dot at the upper right:

    1 SW     2 Y    3 X    4 VCC   •
    5 NC     6 SW   7 NC   8 GND

## License

PCB design and documentation by Anlrt, licensed under CERN-OHL-S-2.0. When distributing boards, provide the complete source or its location and retain the author notice. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
