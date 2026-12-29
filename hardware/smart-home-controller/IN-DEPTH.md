# Smart-Home LCD Masterboard

[← Simple view](README.md) &nbsp;·&nbsp; **In-depth view** &nbsp;·&nbsp; [Portfolio](../../IN-DEPTH.md)

[Revision history](#revision-history) · [Schematic](#schematic-engineering) · [Design changes](#design-review-and-corrective-actions) · [Hardware validation](#future-implementation-plan)

**Revision 1** · I designed my first custom PCB and received five bare boards.

**Revision 11** · The revised design passed KiCad electrical and layout checks. R11 has never been manufactured, assembled or physically tested. Hardware sign-off remains on hold.

## Project objective

I began this project around October 2026 to learn electrical engineering by building a repairable smart-home controller. I wanted a 5-inch touchscreen on the wall near my desk so I could monitor and control devices over my local network.

This was my first custom PCB after introductory breadboard experiments. I spent an estimated 12–16 hours researching components, defining the architecture, drawing the schematic and routing Revision 1. After the boards arrived, I found mistakes in my component choices and connections. The redesign kept the screen, processors and board outline, but changed how the board handles power, programming and recovery.

| Revision 1 · My original layout | Revision 11 · Revised layout |
| :---: | :---: |
| [![Original Revision 1 KiCad front view with the LCD header and MCU debug contacts](images/rev1-original-layout.png)](images/rev1-original-layout.png?raw=1) | [![Revision 11 KiCad front view with the new resistor row above J4 and labeled test pads](images/r11-front.png)](images/r11-front.png?raw=1) |
| [Enlarge Revision 1](images/rev1-original-layout.png?raw=1) | [Enlarge R11](images/r11-front.png?raw=1) |

*Both images are front views rendered from the saved KiCad layouts.* Look just above the two rows of display pins. R11 uses that space for a row of data-line pull-down resistors. The new pads along the bottom edge expose the power rails and ground for testing.

[Combined R11 routing](#combined-routing) · [Full schematic](images/r11-schematic.png?raw=1) · [Vector PDF](images/r11-schematic.pdf)

## Revision history

The main design decision changed over time. I started by trying to fit the controller on four layers. Later, I needed to know what would happen if a computer suspended USB during an update or if the display was missing during recovery.

| Revision | What changed and why |
| --- | --- |
| **R1** | I routed my first board and received five bare PCBs. Reviewing the saved design exposed part-selection errors, a signal short to ground and a missing supply connection. |
| **R2** | The revised design passed its internal checks, but the socket numbering disagreed with the display drawing. A supply trace could land on the first data contact. |
| **R3** | We corrected the two socket rows and added points where the signals could be probed. |
| **R4** | We checked all 40 display contacts against the copper on both sides. A larger 2.2 µH inductor required moving two nearby vias. |
| **R5** | We corrected the printed labels for pins 20 and 40, which carry the touch interrupt and clock. The copper was already correct. We also checked clearance along the full radio module. |
| **R6** | A USB detector identified the power source before enabling the main load. Separate regulation allowed the USB transceiver and the display to use different supply voltages. |
| **R7** | Reviewing the power switch pin instructions revealed a wiring mistake. We returned the timing capacitor to the input supply and added a bypass capacitor next to the USB detector. |
| **R8** | Separate power paths allowed the design to support direct PC programming of the RP2040 while leaving the display and radio off. |
| **R9** | Comparing drill locations with solder-mask openings revealed a risk of solder flowing into nearby holes. We moved four ground vias. USB suspend current remained an open question. |
| **R10** | We replaced direct USB programming with a serial bridge for routine updates. First installation and recovery moved to the wall-powered debug connection so the design would depend less on the processor’s built-in USB bootloader. |
| **R11** | Removing the screen for recovery could leave 20 inputs floating. We added resistors to define their idle voltages. The updater also retries an unanswered startup query without automatically repeating a write. |

[Review the original faults and fixes](#design-review-and-corrective-actions) · [See what remains untested](#future-implementation-plan)

## Intended system

```mermaid
flowchart LR
 D[Touch display] <--> R[RP2040]
 R <--> E[ESP32-C3]
 E <-->|Planned wireless interface| H[External control environment]
```

*Planned system architecture. The display interface and Wi-Fi control still need to be demonstrated on hardware.*

| Design area | Selection and purpose |
| --- | --- |
| Main processor | RP2040 for the GPIO needed by the 16-bit parallel display bus |
| Wireless processor | ESP32-C3 for local Wi-Fi connectivity |
| Display | 5-inch 800 × 480 capacitive touchscreen with a 40-pin connector |
| Power and programming | Micro-USB power and serial updates, with a separate debug connection for setup and recovery |
| Board | Four-layer FR-4, 63.25 × 45.50 mm |

## Schematic engineering

I drew the first schematic while learning how net labels, pin numbers and footprints translate into physical connections. I used AI assistance for component research and datasheet interpretation. The later CAD revisions and verification work were also AI-assisted.

<details>
<summary><strong>Revision 1 · Original schematic excerpts</strong></summary>

| Wireless processor and controls | Main processor and display interface |
| --- | --- |
| ![ESP32-C3 schematic](images/schematic-01.png) | ![RP2040 schematic](images/schematic-mcu.png) |
| **Flash, clock and LCD connector** | **USB and voltage regulation** |
| ![Flash and LCD schematic](images/schematic-03.png) | ![Power schematic](images/schematic-04.png) |

*These four excerpts document the first design.*

</details>

### Revision 11 · Complete schematic

[![R11 schematic, sheet 1 of 1, with drawing borders, circuit sections and revision block](images/r11-schematic.png)](images/r11-schematic.png?raw=1)

**Sheet 1 of 1** · [Vector PDF](images/r11-schematic.pdf) · [Full-size PNG (9,502 × 4,253)](images/r11-schematic.png?raw=1)

To follow one signal across the sheet, start at pin 21 of the display connector J4 on the left. Its data line, `LCD_DB0`, connects to U11 pin 21 in section 01. R51 in section 06 holds that line low when the screen is disconnected.

| R11 · Display interface | R11 · USB power control |
| :---: | :---: |
| [![Section 01 showing U11 through U14 and the display bus signals](images/r11-display-interface.png)](images/r11-display-interface.png?raw=1) | [![Section 04 showing the U18 serial bridge and PC power control](images/r11-usb-power.png)](images/r11-usb-power.png?raw=1) |
| [Enlarge section 01](images/r11-display-interface.png?raw=1) | [Enlarge section 04](images/r11-usb-power.png?raw=1) |

## PCB layout and fabrication

I initially routed the board on six copper layers with blind vias. Moving to four layers and through vias meant reworking many of the connections. I found routing errors later, although I could not establish whether the layer change caused them.

| Manufacturing parameter | Revision 1 order |
| --- | --- |
| Board material | FR-4 TG135 |
| Thickness | 1.6 mm |
| Copper layers | Four |
| Copper weight | 1 oz outer, 0.5 oz inner |
| Quantity | Five bare boards |
| Approximate fabrication cost | $12–15 |

I received five bare Revision 1 boards. The saved layout may differ from the files sent to the manufacturer, so I cannot say which of the later findings apply to those five boards. I ordered flying-probe testing but have no independent results.

R11 keeps the same board outline. Its 2,277 routed segments span the front (1,094), second inner layer (171) and back (1,012), with 387 vias. The design also includes 12 test pads for checking power and signals during bring-up.

### Combined routing

[![R11 combined routing with front copper in red, second inner layer in green and back copper in blue](images/r11-routing.png)](images/r11-routing.png?raw=1)

*Top view plotted from the R11 KiCad board. Red shows the front, green the second inner layer and blue the back. Gold marks vias and through-hole pads. Zone fills are hidden to make the traces visible. The first inner layer has no routed segments.*

[Enlarge the routing view](images/r11-routing.png?raw=1) · [Inspect the front render](images/r11-front.png?raw=1)

## Design review and corrective actions

### What I got wrong on the first board

| Revision 1 finding | How the redesign addressed it |
| --- | --- |
| I selected a 2.2 nH inductor for a regulator that called for 2.2 µH. The values differ by a factor of 1,000. | The replacement is a 2.2 µH Eaton inductor. Its larger body required a new footprint and moving two nearby vias for clearance. |
| A GPIO8 trace intersected a ground via near C10. A separate gap left part of the 3.3 V supply disconnected. | The new route clears the via. The supply pins at U3 connect to the power plane, and the R11 layout check reports no unconnected pads. |
| The traces at the J3 boot header reached pads with no assigned nets. | The revised design assigns the boot signal and ground explicitly. The schematic and PCB now agree on the connections. |

I also reviewed capacitor substitutions and USB chip variants. The R11 parts list identifies a specific 22 µF capacitor for C25 and an exact part number for the USB power switch. The actual power behavior still needs to be measured.

### Why we changed direction

**Display connector.** An early redesign passed internal checks even though the socket rows were numbered incorrectly. A supply trace could land on the display’s first data pin. Comparing the footprint with the panel drawing exposed the mismatch. We corrected the row numbering and checked all 40 contact positions.

**Programming and power.** We moved away from programming the RP2040 directly over USB. With blank flash, the processor can start in its built-in bootloader before our firmware can manage power. R11 uses wall power and the J2 debug connector for first installation and recovery. Routine PC updates use the U18 USB-to-serial bridge once the updater is installed.

**Recovery with the screen removed.** Unplugging the screen to reach J2 also removes any bias it supplies. The translators’ inputs stay active even with their outputs disabled. On R10 that left 16 data inputs, three control inputs and one spare input without a defined voltage. R11 adds twenty 47 kΩ resistors, R51–R70, and sets the controller pins to known levels while waiting.

The R11 KiCad reports show zero electrical-rule violations, layout-rule violations, unconnected pads or schematic-to-PCB mismatches. The review covered 715 pin assignments. Physical validation is still open.

## Future implementation plan

Before hardware sign-off, four questions remain.

| Area | What I still need to verify |
| --- | --- |
| USB power | Does the target power switch respond correctly when the host resets, suspends, resumes or removes its configuration? |
| Supply headroom | The estimated upper current limit plus bypass load leaves only 4.28 mA below the 1.5 A adapter rating. How much margin remains with the actual cable, startup loads and temperature changes? |
| Touch operation | Do the panel’s I/O voltage, pull resistors, reset timing and interrupt behavior match the design? |
| Service access | With the screen and case removed, can I latch and release the J2 probe? Is there enough clearance for the display cable and the J5 service adapter? |

Once the design is cleared for a prototype, I plan to check continuity and isolation, bring up power under a current limit and test the processors, display, touch and wireless functions separately. The next step would be a local device-control demonstration.

## Engineering lessons

I used to check a connector by asking where each pin went. Now I also ask what sets its voltage when the cable is out. That second question is why there is a row of resistors above the display connector on R11.

Getting five boards back from the manufacturer taught me how much work comes before the first power-on. On future boards, I plan to prototype critical circuits earlier and check each part number, unit and footprint before ordering.

[← Simple view](README.md) · [Back to revision history](#revision-history) · [Return to portfolio](../../README.md)
