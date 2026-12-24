# Grounding

> **Summary**
>
> - Use **one solid ground plane**. Separate noisy and quiet circuits by **placement**, not by cutting the plane.
> - Ground is a **conductor with impedance**, not a magic zero-volt point. Ask what current flows where.
> - Split ground only for a specific reason: safety isolation, a very high low-frequency current, or a vendor's tested design. If you split, **no signal crosses the gap** except over the bridge.
> - Connect board ground to a metal chassis **at the I/O connectors**, with short, wide connections.

## 1. What ground really is

| Name | Meaning |
|---|---|
| Signal ground (GND) | The return conductor for circuits |
| Power ground (PGND) | The part of ground carrying switching or load current |
| Analog/digital ground (AGND/DGND) | Labels for chip *pins* or board *regions*, usually the same net |
| Chassis | The metal enclosure |
| Protective earth (PE) | A safety conductor to the building's earth. A legal requirement, not a signal reference |

Drawing different symbols does not separate anything electrically. The copper decides.

## 2. Common-impedance coupling

When two circuits share a stretch of ground, one circuit's current creates a voltage that the other sees:

$$
V_{\text{noise}} = I_{\text{noisy}}\,(R + j\omega L)
$$

**Example.** 2 A of motor return flows through 5 squares of 1 oz plane (2.5 mΩ) under a sensor amplifier. The two ends of the amplifier's ground differ by 5 mV. For a 16-bit ADC with a 3.3 V range, that is about **100 LSB**.

The cure is to **move the current**, by placing the motor connector and driver so that their current does not pass the amplifier. A star connection does this with wiring; good placement does it with a plane.

## 3. The solid plane

- One layer, completely ground, with no traces. This is the best thing you can do for a board.
- Do not route "just one trace" in it. If you must, keep it short, near an edge, parallel to current flow, and never beneath fast nets.
- Watch for **accidental slots**: rows of connector pins or vias whose anti-pads merge. Shrink the anti-pads or stagger the vias.
- Give each ground pin **its own via**, close by.

## 4. Partition by placement

TI's two-part series on mixed-signal grounding (SLYT499, SLYT512) recommends a **single plane, partitioned**. High-frequency return current stays beneath its trace (80% within ±3 heights). So if digital parts *and digital traces* stay in the digital region, their currents stay there too.

```text
 +------------------------+--------------------------+
 |  ANALOG region         |  DIGITAL region          |
 |  sensors, amps, Vref   |  MCU, memory, clocks     |
 |                     +--+--+                       |
 |      analog ------> | ADC | ------> digital       |
 |                     +--+--+                       |
 |      (one continuous ground plane underneath)     |
 +------------------------+--------------------------+
```

Rules that make it work:
1. No digital trace enters the analog region, on **any** layer, and vice versa.
2. Converters straddle the boundary, analog pins facing analog.
3. Digital supply current does not return through the analog region. Check where the power connector is.
4. Toradex calls this a "virtual split" and notes it can outperform a physical split when routing discipline holds.

> **Older advice**
>
> Many documents from the 1990s and 2000s, including TI SLYT166 (2000), advise separate analog and digital planes. Boards then had slower edges, fewer layers, and simpler routing. LearnEMC, run by Todd Hubing, now lists splitting analog and digital planes among the *worst* EMC guidelines. Follow the newer view unless a specific measured reason applies.

## 5. AGND and DGND pins

The names describe what the pins connect to **inside the chip**. They do not tell you to make two board grounds.

- Connect **both** AGND and DGND pins to the same low-impedance ground, at the chip, on the analog region's plane.
- The difference between them must normally stay below ~0.3 V, or substrate diodes conduct.
- This assumes the converter's digital current is small. High-speed converters with large digital currents may need the vendor's scheme.
- Buffer or add series resistors (~33-100 Ω) on the converter's digital outputs, so that they do not drive large bus capacitance with fast current.

## 6. When a split is justified

| Case | Approach |
|---|---|
| **Safety isolation** (mains, patient, high-voltage bus) | Full gap on *every* layer, crossed only by rated isolators. See the `pcb-high-voltage` skill |
| **Large low-frequency current** next to microvolt signals (audio amplifiers, motor drives, precision weighing) | Partial slot or separate return copper that steers the current; joined at one place |
| **Switcher AGND island** | Small quiet island joined to PGND at one point, normally the thermal pad |
| **Ethernet, ESD, chassis areas** | Chassis copper kept apart from GND, linked as the vendor specifies |
| **Electrometer guards** | A guard, not a ground |

If you split:
- Bridge the two sides at **one** wide place, under the converter or component that links them.
- Every signal crossing between the regions crosses **over the bridge**.
- Never run a trace over the gap. If one truly must cross, put a stitching capacitor (≤1 µF) right at the crossing.
- Do not join the halves with a ferrite bead or a thin trace.

## 7. Star, single-point and multi-point

| Scheme | Works for | Fails when |
|---|---|---|
| **Star / single point** | DC to ~100 kHz: audio, power, precision | Wire inductance dominates above ~1 MHz |
| **Multi-point / plane** | Above ~1 MHz: all digital and RF | Large low-frequency currents share the plane |
| **Hybrid** | Mixed systems | - |

In practice: a solid plane, plus **placement that behaves like a star** for the big currents.

## 8. Power-stage ground

- The ground between the input capacitor and the low-side switch carries fast-edged current. Keep it as compact copper **on the same layer as the parts**, then join it to the plane with several vias.
- Small-signal parts (feedback divider, compensation, soft-start) connect to a quiet AGND copper area, which joins PGND at **one point**, usually at the IC's exposed pad.
- Do not let the output capacitor's return share the narrow input-loop copper. ROHM suggests the input- and output-capacitor grounds be 1-2 cm apart for that reason.

Details: the `pcb-power` skill.

## 9. Chassis and earth

**Metal enclosure**
- Bond board ground to the chassis **near the I/O connectors**, with several wide, short connections. LearnEMC lists a good connection near every I/O connection as key to EMC compliance.
- Connector shields go **directly to chassis**, all the way round if possible. No pigtails.
- Other mounting holes: connecting them all to ground usually lowers emissions. Low-frequency ground loops (audio, instrumentation) are the reason to use only one direct bond, with capacitors at the others.

**When a direct connection is not allowed**, a common compromise is 1 MΩ in parallel with 1-100 nF (rated for the test voltage, often 1-2 kV) from GND to chassis. The capacitor passes RF, the resistor bleeds static. Published values vary widely, and LearnEMC cautions that capacitive bonding is often troublesome and should be used only when necessary. **Lay out footprints for a direct link (0 Ω), R, and C at each mounting point** and decide at test time.

**Plastic enclosure**: there is no chassis. Give ESD current a wide, short path along the board edge into the ground plane and out through the cable shield, away from ICs.

**Protective earth** in mains equipment must follow the safety standard: a dedicated low-resistance bond, never through a thin PCB trace alone.

## 10. Stitching

| Where | Spacing |
|---|---|
| Beside each fast signal via | Within ~1 mm; TI allows ≤200 mil in general, ≤50 mil for PCIe Gen 5 |
| Ground pours on outer layers | Every 10-20 mm |
| Board perimeter | $\le\lambda/20$ at the highest frequency of concern (~3.4 mm at 2.45 GHz in a microstrip environment) |
| Along RF traces (CPWG) | $\le\lambda/20$; see the `pcb-rf` skill |
| Shield-can footprint | Dense, every few mm |

## 11. Connectors and cables

- Allocate **30-40% of the pins** to ground on board-to-board and ribbon connectors (TI SLYT512), spread among the signals: ideally one ground next to each fast signal.
- Too few ground pins means that all return current shares a few inductive pins, and the two boards' grounds bounce relative to one another.
- Bring supply and its return through adjacent pins.

## 12. Two-layer boards

1. Dedicate the **bottom to ground**, and place as many parts and traces as possible on top. Treat every bottom trace as an exception.
2. When a trace must use the bottom, make it a **short jumper**, and stitch ground on both sides of it.
3. Fill top-side gaps with ground and stitch to the bottom, forming a **grid** (SZZA009, the fallback when a plane is impossible). Check for isolated regions.
4. Put the MCU near the centre and connectors around the edge. Give it a **ground island** that also covers its crystal, extending ~6 mm (¼ inch) beyond, connected to the main ground at several points.
5. Run power as wide, tree-shaped traces on top, over the bottom ground.
6. Put a capacitor at every supply pin on top, with a direct ground via.
7. Switching converter: input-capacitor loop on top, unbroken ground beneath.
8. USB: keep it short, with coplanar ground on both sides. See `references/stackup.md`.
9. Draw the return path of the fastest five nets by hand and check that none detours.
10. If more than ~15-20 bottom traces break the ground, change to four layers.
