# PCB Rev 3.1

Open [OnionStraws.kicad_pro](design/OnionStraws.kicad_pro) in KiCad 10. This project contains the layout edits made after [Rev 3.0](../rev3.0/README.md) was sent to manufacturing.

## Differences from 2.x

- Upgraded the ESP32 to an ESP32-C6. (I wanted the Thread radio.)
- Replaced the 3.3V and 5V regulators with higher-capacity and more efficient components to accommodate the power requirements of the -C6.
- Added a USB-C port for easier programming.

NOTE! This version of the board does not isolate the board's +5V regulator output from USB bus power. You need to use a shunt jumper cap on the pins in the middle of the board to select the 3.3V regulator's input source. **Do not plug in USB-C and RJ-45 at the same time** - these should only be connected one at a time. Move the jumper when you switch which power source the board is connected to. 

- Added a headphone jack for an optional CT clamp + accompanying voltage divider circuitry.
- Value-engineered some of the components to find cheaper options at JLCPCB.

NOTE! If you're going to use a CT clamp, **use one with a built-in burden resistor**. This board **does not include a burden resistor**.

## Differences between 3.0 and 3.1

I moved the voltage regulators to better match the reference design, because I was admiring the layout again and couldn't help myself but make it even better. Of course I didn't save 3.0's KiCAD project before editing it, why would I do something useful like that?

The regulators work fine on my manufactured 3.0 boards, but they should work even more fine in 3.1. 

The board and schematic embed the footprints and symbols used in the design. Updating them from libraries requires the corresponding KiCad stock libraries, the Espressif add-on, and the external or custom part libraries named in the design. The RJ45 and test point libraries are included locally.

The manufacturing files have been updated for V3.1 **but have not been used or tested yet**. If you want the best version of this board yet, order these files, but do so at your own risk. If you want a board design that has already been manufactured and tested by someone else, use 3.0. 





