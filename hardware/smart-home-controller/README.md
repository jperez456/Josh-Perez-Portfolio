# Smart-Home LCD Masterboard

**R11 · CAD-verified prototype**

**R11 has not been manufactured, assembled or physically tested.** The five bare boards I received were from Revision 1. KiCad’s electrical and layout checks passed for R11. USB power behavior, touchscreen operation and physical fit still need validation.

| R11 front · KiCad render | R11 rear · KiCad render |
| --- | --- |
| [![Front of R11 showing the SWD contacts and two rows of display connector pads](images/r11-front.png)](images/r11-front.png) | [![Rear of R11 showing the display interface, USB serial bridge footprint and antenna keepout](images/r11-rear.png)](images/r11-rear.png) |
| The new resistor pads above J4 set idle levels on the display data lines. The six SWD contacts are at the upper left. | The three footprints below J4 are for the display level translators. The square footprint near the center is for the USB serial bridge. |

## Project objective

I began this project around October 2026 to learn electrical engineering through a useful, repairable and customizable smart-home system. The intended wall-mounted controller uses a 5-inch 800 × 480 capacitive-touch display to monitor and control devices through a local network rather than relying entirely on vendor cloud services.

Revision 1 was my first custom PCB following introductory breadboard experiments. I spent an estimated 12–16 hours researching components, defining the architecture, creating the schematic and routing the board.

## What changed between revisions

R2 passed automated checks with a connector error that could have put 3.3 V on the display’s first data pin, DB0. That changed how I reviewed the board. I started comparing each connector contact with the mating part and checking what happens when a device is unplugged or loses power.

| Revision | Finding and design response |
| --- | --- |
| R1 | Review of the saved layout found a GPIO8 conflict with a ground via, mismatched BOOTSEL pads and a disconnected 3.3 V region. The exact files used for fabrication remain unconfirmed. |
| R2–R5 | Comparing all 40 contacts against the module drawing exposed the incorrect row numbering. R3 corrected the row order, R4 revised the inductor layout and R5 corrected the front labels for pins 20 and 40. |
| R6–R9 | The redesign separated the display supply from the processor supply, added level translation and revised USB power control. Comparing the drill and solder-mask plots exposed via holes that overlapped pad openings. R9 moved those vias. |
| R10 | The PC connection moved to a USB-to-serial bridge. The design uses wall-powered SWD for initial programming and recovery, with serial updates planned for ordinary PC USB ports. |
| R11 | With the display unplugged for servicing, 20 translator inputs could float even when the outputs were disabled. R11 adds 20 bias resistors. The revised firmware holds the processor pins at defined levels during startup. |

## R11 system design

```mermaid
flowchart LR
    USB["Micro-USB"] --> B["USB-to-serial bridge"]
    B <-->|Serial updates| R["RP2040"]
    SWD["SWD programming and recovery"] --> R
    R <-->|16-bit bus and touch| D["Display interface"]
    R <-->|UART| E["ESP32-C3"]
    E -.->|Planned Wi-Fi link| H["Local network"]
```

*Signal paths in the proposed design. The controller interface and wireless integration remain untested.*

| Design area | R11 specification or intent |
| --- | --- |
| Board | Four-layer PCB, 63.25 × 45.5 mm |
| Display | 5-inch 800 × 480 capacitive touchscreen, 40-pin connector |
| Processing | RP2040 for the display and touch interface, ESP32-C3 for planned wireless connectivity |
| Power | Micro-USB input from a specified 5 V, 1.5 A wall adapter for normal operation |
| Service access | SWD for the RP2040 and a separate UART header for ESP32-C3 recovery |

## What I verified

- **Electrical and layout checks.** KiCad 10.0.5 reported zero electrical-rule violations, design-rule violations, unconnected pads or schematic-to-PCB mismatches. All nine previously ignored check categories were enabled.
- **Design files.** All 715 numbered pin assignments matched the board, including intentional no-connects. The export checks covered 2,277 routed segments and 464 drill and slot records.
- **Firmware simulation.** The updater model exercised 230 simulated interruptions. It selected either the previous image or a complete new image. When the target missed its first status query, the revised uploader retried that query without repeating flash writes.

### What still needs testing

- **USB power.** Measure current when a PC denies or withdraws configuration, resets the bus or suspends an update. Confirm that switching the controller off disconnects both target power and USB data.
- **Wall power.** The upper current-limit estimate plus other input loads leaves about 4 mA below the 1.5 A adapter rating. I still need to measure startup current, cable losses and peak demand with the backlight and radio active.
- **Display and enclosure.** Verify the actual panel’s logic levels and touch response. The CAD model shows that the SWD probe interferes with the closed lid, so the service plan requires disassembly. Probe seating and release still need a physical fit check.

## Revision 1 · Original design and fabrication

[![Revision 1 KiCad front render](images/pcb-front.png)](images/pcb-front.png)

*Original KiCad render of the first design. The schematic and routing views below also document Revision 1.*

### Schematic engineering

| Wireless processor and controls | Main processor and display interface |
| --- | --- |
| ![ESP32-C3 schematic](images/schematic-01.png) | ![RP2040 schematic](images/schematic-mcu.png) |
| **Flash, clock and LCD connector** | **USB and voltage regulation** |
| ![Flash and LCD schematic](images/schematic-03.png) | ![Power schematic](images/schematic-04.png) |

*Original KiCad schematic sections from the first design iteration. Click an image to inspect it in detail.*

I organized the schematic around the processors, display connector, flash memory, clock circuit, USB interfaces and power regulation. I used AI assistance for datasheet interpretation, part selection, later CAD revisions and firmware simulation.

### PCB layout and fabrication

[![Combined KiCad routing view of the LCD masterboard](images/pcb-layout-combined.png)](images/pcb-layout-combined.png)

*Combined KiCad routing view showing component footprints, vias and traces in red and blue. Click the image for the full-size layout.*

Routing congestion prompted a migration from six copper layers with blind vias to four layers with through vias. This required substantial rework of net assignments and routing. The migration may have contributed to remaining connectivity errors, but that causal relationship is not established.

| Manufacturing parameter | Ordered specification |
| --- | --- |
| Board material | FR-4 TG135 |
| Thickness | 1.6 mm |
| Copper layers | Four |
| Copper weight | 1 oz outer, 0.5 oz inner |
| Quantity | Five bare boards |
| Approximate fabrication cost | $12–15 |

Five boards were received. The fabrication files may differ from the saved Revision 1 layout. Flying-probe testing was ordered, but independent results were not established.

### Lessons from the first boards

After fabrication, I revisited the inductor specifications, capacitor substitutions and exact USB IC variants. The most useful change to my process was checking the physical interface independently of the schematic. A connector symbol and footprint can agree with each other and still disagree with the part that plugs into them.

[Return to portfolio](../../README.md)
