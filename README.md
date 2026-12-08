# ESPHome GE Laundry UART

Local Home Assistant control and monitoring for compatible GE appliances through ESPHome and the appliance's GEA serial bus.

> [!WARNING]
> The appliance uses an 8P8C modular connector that looks like Ethernet, but it is **not Ethernet**. Do not connect it to network equipment.

![Assembled Rev 2-era adapter](pcb/rev2.0/images/assembled-board.jpg)

This fork includes the [manufactured Rev 3.0 hardware](pcb/rev3.0/README.md), the [Rev 3.1 KiCad layout](pcb/rev3.1/README.md), and the [printed Rev 3 enclosure](case/rev3/README.md).

The project began as an effort to integrate a GE washer and dryer with Home Assistant. An ESP32 powered by the appliance communication port reports information such as remaining time and cycle completion through ESPHome. Early work involved researching the GEA2 and GEA3 protocols and the U+ Connect module; later, [GE Appliances](https://github.com/geappliances) and [FirstBuild](https://firstbuild.com/inventions/home-assistant-adapter/) published additional hardware and protocol information. The maintained ESPHome implementation now lives in [mguaylam/esphome-gea](https://github.com/mguaylam/esphome-gea), while this repository provides compatible hardware, reference configurations, manufacturing files, and enclosures.

## Getting started

### I already have a board

Follow the [firmware setup guide](firmware/README.md) to choose a GEA2 or GEA3 configuration, flash the board, connect it to Home Assistant, and check the status LEDs. The [Rev 2 enclosure](case/rev2/README.md) includes ready-to-print files.

### I want to order a board

#### New! ESP32-C6 design

There are two revisions of the ESP32-C6 board available:

| Revision | Status | Ordering information |
| --- | --- | --- |
| Rev 3.1 | Latest design, untested | [Rev 3.1 files and documentation](pcb/rev3.1/README.md) |
| Rev 3.0 | Manufactured and tested | [Rev 3.0 manufacturing files and documentation](pcb/rev3.0/README.md) |

Rev 3.1 incorporates some minor layout improvements over Rev 3.0, primarily around the voltage regulators. The manufacturing files have been updated, but this revision has not yet been manufactured or tested.

If you want the latest design and don't mind being the first to test it, order Rev 3.1. If you want a board that has already been manufactured and tested on actual appliances, order Rev 3.0.

**Use the Gerber, BOM and CPL files corresponding to the revision you intend to order.** The ordering guide below applies only to Rev 2.2.

Rev 3.0 was quoted at approximately US$25 per board, including shipping, for a batch of five. The ESP32-C6 and the new regulators did increase the BOM cost, unfortunately.

#### Existing ESP32 designs

Start with [PCB Rev 2.2](pcb/rev2.2/README.md), then follow the [step-by-step ordering guide](pcb/ORDERING.md). Rev 2.2 corrects the known Rev 2.0 and Rev 2.1 board-file problems.

**Current status:** Rev 2.2 is the recommended manufacturing candidate; physical testing is still pending. A JLCPCB quote checked on September 19, 2026 was **$78.07 before shipping and tax for five fully assembled boards**, or about **$15.61 per board**. Prices and component availability can change.

Older boards and the complete change history are listed in the [PCB revision index](pcb/README.md). Hardware contributors should also read the [contribution guide](CONTRIBUTING.md).

## Related projects

- [GE Appliances organization](https://github.com/geappliances)
- [FirstBuild Home Assistant adapter](https://firstbuild.com/inventions/home-assistant-adapter/)
- [puddly/casserole](https://github.com/puddly/casserole)
- [GEMakers/green-bean](https://github.com/GEMakers/green-bean)
- [doitaljosh/gea-interface-board](https://github.com/doitaljosh/gea-interface-board)
- [doitaljosh/ge-appliances-re](https://github.com/doitaljosh/ge-appliances-re)
- [doitaljosh/geabus-documentation](https://github.com/doitaljosh/geabus-documentation)
- [simbaja/gehome](https://github.com/simbaja/gehome)
- [GE Appliances Home Assistant adapter](https://github.com/geappliances/home-assistant-adapter)
- [GE Appliances Home Assistant examples](https://github.com/geappliances/home-assistant-examples)
- [GE Appliances Home Assistant bridge](https://github.com/geappliances/home-assistant-bridge)
