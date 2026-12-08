# Order a PCB

You do not need KiCad to order a board. The steps below use JLCPCB and apply to Rev 3.1, Rev 3.0, and Rev 2.2.

[Back to the project overview](../README.md) · [PCB revision index](README.md)

## Download the files for your revision

Download the Gerber ZIP (board fabrication), BOM (parts list), and CPL (part placement) from the same revision.

### Rev 3.1

Latest ESP32-C6 design. It has yet to be manufactured or tested. [PCB Rev 3.1 details](rev3.1/README.md)

- [Gerber ZIP](rev3.1/manufacturing/OnionStraws-rev3.1-JLCPCB-Fabrication.zip)
- [BOM](rev3.1/manufacturing/OnionStraws-rev3.1-JLCPCB-BOM.csv)
- [CPL](rev3.1/manufacturing/OnionStraws-rev3.1-JLCPCB-CPL.csv)

### Rev 3.0

ESP32-C6 design manufactured and tested on a washer and dryer. [PCB Rev 3.0 details](rev3.0/README.md)

- [Gerber ZIP](rev3.0/manufacturing/OnionStraws-JLCPCB-Fabrication.zip)
- [BOM](rev3.0/manufacturing/OnionStraws-JLCPCB-BOM.csv)
- [CPL](rev3.0/manufacturing/OnionStraws-JLCPCB-CPL.csv)

### Rev 2.2

Earlier ESP32 design awaiting its first assembled-board test. Order the minimum quantity first. [PCB Rev 2.2 details](rev2.2/README.md)

- [Gerber ZIP](rev2.2/manufacturing/GERBER-OnionStraws-rev2.2.zip)
- [BOM](rev2.2/manufacturing/BOM-OnionStraws-rev2.2.csv)
- [CPL](rev2.2/manufacturing/CPL-OnionStraws-rev2.2.csv)

[Continue to the ordering steps](#place-the-order).

## Place the order

1. Open the JLCPCB PCB quote page and upload the Gerber ZIP.
2. Check the layer count and board dimensions detected from your Gerber ZIP. For Rev 2.2, expect two layers and about 88.6 mm by 30.0 mm. Use the standard 1.6 mm board thickness.
3. Choose five PCBs and enable PCB assembly for all five boards.
4. Select economic, top-side assembly.
5. Upload the matching BOM and CPL when prompted.
6. Review the board and component-placement previews. Resolve any missing, unselected, or obviously misplaced parts before continuing.

## Rev 2.2 price estimate

A JLCPCB quote checked on September 19, 2026 was **$78.07 before shipping and tax for five fully assembled boards**, or about **$15.61 per board**. Treat this as a dated estimate because component stock and pricing change.

## Before paying

Before continuing, check that:

- The board outline and layer count match the uploaded Gerber ZIP and selected revision.
- Assembly is enabled for all five boards on the top side.
- The component-placement preview looks aligned with the board.
- The parts list has no unresolved or unselected items.

Use your revision’s PCB details above to check the order preview.

## When the boards arrive

1. Check for bent connectors, loose parts, or visible solder bridges.
2. Follow the [firmware setup guide](../firmware/README.md) to flash the board.
3. Do not connect it to an appliance until the 3.3 V and 5 V power rails have been checked.

If you do not have the tools to check the power rails, use a board that has already been checked.
