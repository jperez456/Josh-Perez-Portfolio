# Smart-Home LCD Masterboard

**Status:** Revision 1 — five bare PCBs received. Design corrections, assembly, firmware and functional validation pending.

![KiCad render of LCD masterboard](images/pcb-front.png)

*KiCad design render, not a photograph of an assembled board.*

## Project objective

I began this project around October 2026 to learn electrical engineering through a useful, repairable and customizable smart-home system. The intended wall-mounted controller uses a 5-inch 800 × 480 capacitive-touch display to monitor and control devices through a local network rather than relying entirely on vendor cloud services.

This was my first custom PCB following introductory breadboard experiments. I spent an estimated 12–16 hours researching components, defining the architecture, creating the schematic and routing the board.

## Intended system

```mermaid
flowchart LR
 D[Touch display] <--> R[RP2040]
 R <--> E[ESP32-C3]
 E <-->|Planned wireless interface| H[External control environment]
```

*Conceptual architecture. Firmware and wireless integration have not been implemented.*

| Design area | Selection and purpose |
| --- | --- |
| Main processor | RP2040 selected for GPIO availability and display interfacing |
| Wireless processor | ESP32-C3 selected for wireless connectivity and familiarity |
| Display | 5-inch 800 × 480 touchscreen, balancing cost and size |
| Power and programming | Micro-USB interface, power switch and status LED |
| Board | Four-layer FR-4, approximately 63.25 × 45.5 mm |

## Schematic engineering

| Wireless processor and controls | Main processor and display interface |
| --- | --- |
| ![ESP32-C3 schematic](images/schematic-01.png) | ![RP2040 schematic](images/schematic-mcu.png) |
| **Flash, clock and LCD connector** | **USB and voltage regulation** |
| ![Flash and LCD schematic](images/schematic-03.png) | ![Power schematic](images/schematic-04.png) |

*Original KiCad schematic sections from the first design iteration. Click an image to inspect it in detail.*

**Design and learning context:** I developed this first custom PCB while learning schematic symbols, net labels, net assignments and component-value notation. The original design illustrates my learning process; subsequent reviews identified corrections required before functional validation.

I organized the schematic around the processors, display connector, flash memory, clock circuit, USB power/data interfaces and power regulation. I researched component requirements and used AI assistance for datasheet interpretation and part selection. The schematic includes supply decoupling, programming/debug connections and reset/boot controls. The display interface uses a 16-bit parallel data bus and a 40-pin connector; these are intended interfaces, not tested operation. Exact component variants and connectivity need further review.

## PCB layout and fabrication

[![Combined KiCad routing view of the LCD masterboard](images/pcb-layout-combined.png)](images/pcb-layout-combined.png)

*Combined KiCad routing view showing component footprints, vias and traces in red and blue. Click the image for the full-size layout.*

Routing congestion prompted a migration from six copper layers with blind vias to four layers with through vias. This required substantial rework of net assignments and routing. The migration may have contributed to remaining connectivity errors, but that causal relationship is not established.

| Manufacturing parameter | Ordered specification |
| --- | --- |
| Board material | FR-4 TG135 |
| Thickness | 1.6 mm |
| Copper layers | Four |
| Copper weight | 1 oz outer; 0.5 oz inner |
| Quantity | Five bare boards |
| Approximate fabrication cost | $12–15 |

Five boards were received. The manufacturing exports may differ from the currently reviewed KiCad snapshot. Flying-probe testing was ordered, but independent results were not established.

## Design review and corrective actions

After fabrication, I identified component-selection issues involving inductor specifications, capacitor substitutions and exact USB IC variants. The schematic records C25 as 22 µF; the inductor value notation requires correction and verification against the regulator requirements. Subsequent electrical-rule and design-rule checks identified unresolved connectivity and layout findings.

The next revision will reconcile the schematic, PCB, component list and manufacturing files; correct unintended shorts and missing connections; review power regulation and footprints; and document any justified checker exceptions before release.

## Future implementation plan

1. Complete schematic, footprint, component and routing corrections for Revision 2; resolve or explicitly justify rule-check findings.
2. Manufacture the corrected revision and assemble it after developing SMD soldering skills.
3. Perform continuity and isolation checks, current-limited power bring-up, processor programming, display, touch and wireless tests independently.
4. Develop the controller interface and test approved smart-home functions against a controlled local environment.
5. Evaluate enclosure design, reliability, maintainability and additional device compatibility before broader deployment.

## Engineering lessons

This project taught me that successful fabrication is not equivalent to a functional circuit. Exact orderable part numbers, footprint matching, net consistency, layer transitions and pre-manufacturing verification all matter. Future projects will emphasize early breadboard or perfboard prototypes and explicit design-review gates.

[Return to portfolio](../../README.md)
