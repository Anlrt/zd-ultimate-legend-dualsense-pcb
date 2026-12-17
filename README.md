# ZD Ultimate Legend DualSense stick PCB

Single-sided KiCad PCB for mounting a DualSense-pinout stick in the stock ZD Ultimate Legend module housing. The PCB replaces the board inside the removable module and mates with the controller's eight pogo pins.

<img src="docs/pcb-copper.png" alt="Copper side of the revision B PCB, showing the pogo pads and three housing notches" width="420">

**Revision B is a prototype.** KiCad ERC and DRC pass. Physical fit and operation in the controller have yet to be verified on a manufactured board.

## KiCad files

Open [ZD-UL-DualSense.kicad_pro](ZD-UL-DualSense.kicad_pro) in KiCad 10. The project includes the schematic, PCB layout, design rules, and local symbol and footprint libraries.

![Schematic showing the eight pogo pads, the two stick axes, and the click switch](docs/schematic.png)

## Fabrication

[Download the revision B Gerber and drill archive](ZD-UL-DualSense-Gerber.zip).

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
| Mask and legend | Mask on the copper side with pogo and inscription openings. Silkscreen is optional. |

The mechanical outline comes from Anlrt's caliper measurements of the stock PCB. The opposing notches are each 2.75 mm wide, with 21.30 mm measured between their bottoms. The third notch is 3.00 mm wide, with 23.45 mm measured from its bottom to the opposite board edge. The opposing notches are modeled symmetrically.

## Assembly

Insert the stick from the side opposite the pogo contacts and solder its leads on the copper side. Before powering the first board, check lead fit and cap travel in the stock housing. Compare the pogo pad assignments against the stock module and check for a short between supply and ground.

Viewed from the pogo-contact side, with the wider notch at the bottom and the orientation dot at the upper right:

    1 SW     2 Y    3 X    4 VCC   •
    5 NC     6 SW   7 NC   8 GND

## License

PCB design and documentation by Anlrt, licensed under CERN-OHL-S-2.0. When distributing boards, provide the complete source or its location and retain the author notice. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
