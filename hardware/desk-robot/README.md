# AI Desk Robot

**Status:** Assembled physical prototype; initial power-on observed. Firmware, motion and AI integration remain unvalidated.

![Assembled desk robot prototype](images/prototype-updated.jpeg)

*Assembled desk robot prototype showing the printed enclosure, round display and camera mount.*

## Project objective

I wanted to create a physical interface for a local AI assistant that would let me speak a wake word, receive information and interact with an expressive device without opening an application. This project combines mechanical design, embedded electronics, fabrication and future AI integration.

Development took approximately 20 hours across planning, measurement, CAD, printing, soldering and assembly. Materials cost approximately $50, including reusable consumables but excluding initial tool purchases.

## Intended hardware architecture

```mermaid
flowchart TD
 H[External host interface - planned] <--> S[ESP32-S3 camera and microphone]
 H <--> C[ESP32-WROOM-32D controller]
 C --> D[Round display]
 C --> A[Audio amplifier and speaker]
 C --> M[Four servo actuators]
 P[Power input] --> R1[Servo supply]
 P --> R2[Logic supply]
 R1 --> M
 R2 --> C
 R2 --> S
```

*Intended signal and power architecture. Host communications and integrated operation have not been validated.*

| Subsystem | Design purpose |
| --- | --- |
| Mechanical enclosure | Ventilated PLA base, rotating body, articulated head and removable magnetic faceplate |
| Main controller | Display, audio and actuator control |
| Camera controller | Camera and microphone input for host-side processing |
| Actuation | Four positional servos for body, head and pointing mechanism |
| Power distribution | Separate buck-regulator outputs for actuator and electronics loads |

## Mechanical design and iteration

I created the original base and head geometry in FreeCAD, measured physical components with calipers and compared their dimensions against CAD. A coding agent contributed AI-assisted CAD revisions through the SolidCraft workflow. I evaluated geometry, fitment and manufacturability, and printed and assembled the prototype.

The faceplate and servo holder were particularly difficult to fit. I wanted the rotating body to remain detachable, the head to mount securely to its tilt servo, and the actuator to remain concealed without preventing movement or maintenance. These requirements drove repeated design changes.

### Concept development and dimensional planning

| Enclosure and mounting concepts | Component measurements and packaging |
| --- | --- |
| <a href="images/notebook-enclosure-concepts.jpeg"><img src="images/notebook-enclosure-concepts.jpeg" width="320" alt="Notebook sketches of the magnetic faceplate, split enclosure and base"></a> | <a href="images/notebook-component-measurements.jpeg"><img src="images/notebook-component-measurements.jpeg" width="320" alt="Notebook measurements and sketches for the ESP32 board, display, speaker and perfboard"></a> |

*These pages capture my initial brainstorming. I revised or dropped several ideas as the design evolved.*

### Isometric CAD views

[![Isometric views of the head housing and removable faceplate](images/cad-head-and-faceplate.png)](images/cad-head-and-faceplate.png)

*Head housing (left) and removable faceplate (right), showing the display recess, mounting tabs and the back of the faceplate.*

[![Isometric views of the front and rear body shell halves](images/cad-body-shell.png)](images/cad-body-shell.png)

*Front and rear body shell halves, showing their interior features and the rear mounting shelf.*

[![Isometric views of the ventilated base tray and lid](images/cad-base-and-lid.png)](images/cad-base-and-lid.png)

*Base tray (left) and lid (right), showing the speaker grille, side vents, mounting posts and lid openings.*

### Prototype videos

| Head and display bench clip · 11 seconds | Internal assembly walkthrough · 22 seconds |
| --- | --- |
| <a href="media/head-and-display-assembly.mp4"><img src="images/head-and-display-bench-preview.jpeg" width="220" alt="Video preview of the round display and head bracket during a bench check"></a> | <a href="media/internal-assembly-walkthrough.mp4"><img src="images/internal-assembly-walkthrough-preview.jpeg" width="220" alt="Video preview of the open robot enclosure and internal wiring"></a> |
| Shows the head assembly and changes in its angle during a bench check; controlled servo operation is not established. | Shows the open enclosure, the controller and perfboard, and the wire routing around the body servo. |
| [Open video](media/head-and-display-assembly.mp4) | [Open video](media/internal-assembly-walkthrough.mp4) |

*Both clips are silent.*

## Electrical design

| Electronics assembly | Internal wiring |
| --- | --- |
| ![Electronics assembly](images/electronics-assembly.jpeg) | ![Internal wiring](images/internal-wiring.jpeg) |

*Development-stage physical assembly, not a production electrical installation.*

![Open base showing the perfboard, two buck converters, speaker and wiring](images/base-wiring.jpeg)

*Inside the printed base, two buck converters sit alongside the hand-soldered perfboard and speaker.*

I assembled a hand-soldered perfboard circuit and wiring harness. I deliberately chose two buck converters rather than relying on a single regulator for all loads: one supply for the servo actuators and a second for logic and electronics. My objective was to distribute the current demand and reduce the risk of overloading an individual converter. An additional engineering benefit of separate regulated rails is potentially reducing the effect of servo startup and stall-current transients on sensitive controllers. This does not guarantee adequate current capacity or electrical isolation. The upstream supply, wiring and both converters must be rated for the actual loads; rail stability, peak current and thermal performance remain to be measured.

The KiCad wiring reference is an assembly aid rather than production-ready PCB documentation. My updated wiring reference shows four servo symbols, matching the physical actuator count. The substitute controller symbol still requires reconciliation against the actual ESP32-S3 module and pin assignments before firmware development. Exact installed servo variants and regulator ratings remain subject to verification.

[![Desk robot KiCad schematic showing power, controller, display, audio and servo connections](images/prototype-wiring-schematic.png)](images/prototype-wiring-schematic.png)

*Prototype wiring reference showing the separate regulator outputs, controller, display, audio and four servo symbols. Click the image for the full-size schematic.*

## Validation status

| Subsystem | Current evidence | Next verification |
| --- | --- | --- |
| Enclosure and assembly | Physically built | Mechanical clearances and safe travel |
| Power | Both controllers and display illuminated | Rail voltages and load current |
| Motion | Four actuators installed | Individual servo movement |
| Audio and camera | Hardware included | Capture, playback and host interfaces |
| AI interaction | Intended architecture | Firmware and end-to-end communication |

During assembly, copper pads detached from the soldered laser module, leaving its connecting wires disconnected. The damaged pointing module is nonfunctional and should remain disconnected; exposed ends should be insulated before power testing. A non-laser alternative is preferred. Motion, speech, vision and AI connectivity have not been validated.

## Future implementation plan

1. Reconcile the wiring reference with installed parts and verify regulator ratings, grounding and peak-load requirements.
2. Perform current-limited electrical bring-up and inspect mechanical travel; keep the damaged pointing module disconnected.
3. Develop and test firmware for individual actuators, display, camera and audio functions.
4. Validate host communication and approved assistant interactions in stages.
5. Review mechanical fit, serviceability and power behavior before considering a smaller enclosure or dedicated PCB.

## Engineering lessons

The project demonstrated the importance of physical measurements, serviceable joints, component fit, power distribution and staged validation. My next iteration will prioritize electrical bring-up and firmware before reducing enclosure size or designing a dedicated PCB.

[Return to portfolio](../../README.md)
