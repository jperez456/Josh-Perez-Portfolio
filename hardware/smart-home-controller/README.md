# Smart-Home LCD Masterboard

**Simple view** &nbsp;·&nbsp; [In-depth view →](IN-DEPTH.md) &nbsp;·&nbsp; [Portfolio](../../README.md)

I designed my first circuit board for a 5-inch wall touchscreen to control devices on my home network.

| Revision 1 · My original layout | Revision 11 · Revised layout |
| :---: | :---: |
| [![Original Revision 1 KiCad front view with the LCD header and MCU debug contacts](images/rev1-original-layout.png)](images/rev1-original-layout.png?raw=1) | [![Revision 11 KiCad front view with the new resistor row above J4 and labeled test pads](images/r11-front.png)](images/r11-front.png?raw=1) |
| [Enlarge Revision 1](images/rev1-original-layout.png?raw=1) | [Enlarge R11](images/r11-front.png?raw=1) |

*Front views from KiCad. I received five bare boards from Revision 1.*

## What changed?

- **Original design.** I chose the wrong inductor. A later review of my layout also found a signal trace touching ground and a gap in a power connection.
- **Redesign.** We replaced the inductor, rerouted the connections and separated routine USB updates from recovery. The new row of resistors above the display connector is intended to hold the data lines at a known voltage when the screen is unplugged.

**R11 passed KiCad electrical and layout checks.** It has never been manufactured, assembled or physically tested. Hardware sign-off is on hold until USB power, supply headroom, touch operation and service access are verified.

[See all 11 revisions](IN-DEPTH.md#revision-history) · [R11 routing](IN-DEPTH.md#combined-routing) · [Full R11 schematic](images/r11-schematic.png?raw=1) · [Vector PDF](images/r11-schematic.pdf) · [What I learned](IN-DEPTH.md#engineering-lessons)
