# Fan Headers

The headers on the motherboard are Molex KK-series RPC headers (PN: 171856-0004).  This is the standard header/connector for connecting 4-pin fans to circuit boards.  For more information, refer to the [product page](https://www.molex.com/molex/products/datasheet.jsp?part=active/1718560004_PCB_HEADERS.xml).

| Pin | Provides |
|:-:|:--|
| 1 | GND |
| 2 | +12V |
| 3 | Sense |
| 4 | PWM |

# Power Connector

The power connector is part of Molex's Micro-Fit line.  The receptacle is the Micro-Fit 3.0 5-circuit surface-mount header (PN: 43650-0512).  The other end is a standard SATA female power cable.  For more information, refer to the [product page](https://www.molex.com/molex/products/datasheet.jsp?part=active/0436500512_PCB_HEADERS.xml).

| Pin | Provides |
|:-:|:--|
| 1 | +3.3V |
| 2 | GND |
| 3 | +5V |
| 4 | GND |
| 5 | +12V |

# Addressable RGB Headers

Each addressable RGB header uses [Molex SL connector](https://www.molex.com/molex/products/family?key=sl_connectors&channel=products&chanName=family&pageTitle=Introduction) line.  This is the same connector that Corsair uses on their RGB products.  They are **not** compatible with Corsair products without using an adaptor as the pinouts are different.

Pins 2 and 3 carry the same information for convenience as this allows a simple pinout for the WS2813 LEDs.

More information about the header (PN: 15-91-3044) being used can be found [here](https://www.molex.com/pdm_docs/sd/015913044_sd.pdf).

| Pin | Provides |
|:-:|:--|
| 1 | +5V |
| 2 | Data |
| 3 | Data (Backup) |
| 4 | GND |

# RGBW Header

This will be one 4-pin Molex KK-series PCB header.  It's not fancy, but will work perfectly well for what I need it to.  Also known as "standard pin headers".

| Pin | Provides |
|:-:|:--|
| 1 | +12V |
| 2 | Green |
| 3 | Red | 
| 4 | Blue |
| 5 | White/UV |