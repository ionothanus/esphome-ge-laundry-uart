# Rev 3 enclosure

![Rev 3 enclosure render](images/case-render.png)

- [Base STL](exports/onionstraws_base_3.1.stl)
- [Lid STL](exports/onionstraws_lid_3.1.stl)

The [updated Rev 3.1 Fusion archive](v3.1-case.f3z) uses the Rev 3 board mounting pattern and updated PCB reference.

The LED light pipes work pretty well with a translucent PLA or other 3D-printed material.

You can use the same print orientation/support recommendations as in the rev 2 case.
![Example print support arrangement](images/print-supports.png)

## Testing notes

3.1's case is technically unprinted. Instead, these 3.0 STL exports were used to print the enclosure for the [Rev 3.0 PCB](../../pcb/rev3.0/README.md).

- [3.0 Base STL](exports/onionstraws_base_v3.stl)
- [3.0 Lid STL](exports/onionstraws_lid_v3.stl)

However, the primary change between case 3.0 and case 3.1 was shifting the mounting hole I forgot I moved on the 3.0 PCB. It was only 0.5mm in one direction, so the old hole worked OK on the new board. 

If you want to work with what I actually printed, the [3.0 editable Fusion archive](v3-case.f3z) contains the enclosure design.

# Case-specific changes from v2

- Added holes for the CT clamp headphone jack + the USB-C port.
- Increased the height of the rear of the case (the narrow ESP32 end of things) to make space for new SMT components like the +5V selection header.
- Reworked the mounting holes. I didn't understand why they were countersunk on both ends, and I wanted to use some hardware I had on hand, so the lid has a hex cutout for an M3 nut, and the base's holes counterbore for the M3 socket head cap screws I had (making the base lie flat, and accommodating any excess screw through the nut on the top of the device). 
- Made the base a little deeper and hollowed it out to make room for more of the SMT pins poking through the bottom (plus a fly-wire I had to add to my boards for reasons... shh).
- Moved the LED light pipes to accommodate the LED moves on the board & made space for the tall capacitor that got added near them.
- Removed the offset face filling in some of the lid volume; it made for some sharp/unsupported corners, and also seemed to make the lid thicker than necessary.

[Back to the enclosure index](../README.md) · [PCB revisions](../../pcb/README.md)
