# Workflow, Placement and Routing

> **Summary**
>
> - Placement decides most of the result. If routing is painful, go back and fix placement.
> - Set the **stackup and design rules before routing**. Changing them later means starting again.
> - Order of work: mechanical → connectors → power stages → critical ICs and their capacitors → everything else.
> - Route in order of difficulty: hot loops, then the fastest and most sensitive nets, then power, then slow signals.

## 1. The process

1. **Schematic review.** Layout cannot fix a wrong circuit.
2. **Collect layout guidance.** Read the layout section of every datasheet, and open the evaluation-board files for each regulator, RF part and processor.
3. **Classify nets** (table in section 2).
4. **Mechanical import**: outline, mounting holes, connector positions, height limits, keep-outs.
5. **Stackup** agreed with the fabricator. See `references/stackup.md`.
6. **Design rules** entered: fabricator limits, impedance widths, clearances by voltage, net classes.
7. **Floorplan** functional blocks.
8. **Place** in detail, then review placement *before routing*. This is the cheapest review point in the project.
9. **Route** critical nets, review, then route the rest.
10. **Planes and pours**, stitching, thermal vias.
11. **DRC**, then the manual checks in `references/review-checklist.md`.
12. **Silkscreen, test points, fiducials, panel.** See the `pcb-manufacturing` skill.
13. **Output files**, checked in an independent Gerber viewer.

## 2. Before you place anything

Mark up the schematic. For every net or block, record:

| Class | Examples | What it needs |
|---|---|---|
| Hot loop | Buck input loop, gate drive, GaN | Shortest loop; placed first |
| High current | Input power, motor phases | Wide copper, vias in parallel, Kelvin sense |
| Controlled impedance | USB, Ethernet, PCIe, DDR, RF | Defined width/gap, solid reference |
| Clock | Oscillators, SPI clock, REFCLK | Short, spaced, series resistor |
| Sensitive analog | ADC inputs, references, feedback nodes | Short, away from noise |
| High impedance | Electrometer, pH, photodiode, crystal | Tiny node, guard, clean surface |
| High voltage | Mains, >50 V rails | Creepage and clearance |
| External | Anything that leaves the board | ESD protection and filtering at the connector |
| Slow | LEDs, enables, straps | Whatever space is left |

Then write down maximum current, voltage, edge time, and target impedance for each non-slow net.

## 3. Floorplanning

Divide the board into **zones** by noise and speed:

```text
 +---------------------------------------------------------------+
 | POWER IN      |  SWITCHERS   |   DIGITAL CORE   |  RF         |
 | connector,    |  hot loops   |   MCU, memory,   |  radio,     |
 | fuse, TVS,    |  inductors   |   clocks         |  antenna at |
 | filter        |              |   (board centre) |  board edge |
 |---------------+--------------+------------------+-------------|
 | HIGH-CURRENT OUTPUTS         |  ANALOG FRONT END (quiet)      |
 | motor, load connectors       |  sensors, reference, ADC       |
 +---------------------------------------------------------------+
      power flows left to right; its return never crosses ANALOG
```

- Put noisy and sensitive blocks at **opposite ends**, and make sure the high-current path between power input and heavy loads does not run through the quiet area.
- Keep the fastest circuitry **away from connectors**, near the board centre.
- Group connectors along **one edge** where possible. Cables on opposite sides of a board let noise current flow across it and drive both cables as a dipole antenna.
- Put mixed-signal converters **on the boundary** between analog and digital zones.
- Follow the **signal flow**: input → conditioning → conversion → processing. Avoid doubling back.
- Put antennas at an edge or corner with nothing beneath.

## 4. Placement

Place in this order:

1. **Fixed items**: connectors, mounting holes, switches, LEDs, displays, antennas.
2. **Power stages**: input capacitor, switches/IC, inductor, output capacitor as one tight group.
3. **Main ICs**, rotated so buses leave towards their destinations without crossing.
4. **Decoupling capacitors**, at the pins, before anything else can take the space.
5. **Parts that must sit at a pin**: crystals and load capacitors, feedback dividers, reference capacitors, series termination at the driver, end termination at the receiver.
6. **ESD and filters** at the connectors.
7. Everything else.

Checks while placing:

- **Unrouted connection lines ("ratsnest")** should be short with few crossings. Rotate and swap parts until they are. Swap pins or ports in the schematic where the device allows.
- Leave **routing channels** between ICs, more than you expect around BGAs.
- Leave space for **rework and probing**.
- Keep a **consistent orientation** for polarised parts.
- Keep heat sources away from precision references, electrolytic capacitors, crystals and temperature sensors.
- Keep ceramic capacitors away from board edges, screw holes and break lines. See the `pcb-manufacturing` skill.
- Prefer all parts **on one side**. If you use both, keep heavy parts on one.

> **Placement review test**
>
> For each regulator, can you draw the input loop in one short stroke? For each IC, does each supply pin have a capacitor beside it? For each connector, is protection the first thing the signal meets? If not, do not start routing.

## 5. Design rules

Suggested starting rules for an inexpensive four-layer board. Always check your fabricator's current capability page.

| Rule | Comfortable default | Typical low-cost limit |
|---|---|---|
| Trace / space | 0.15 / 0.15 mm (6 mil) | 0.09-0.10 mm |
| Signal trace | 0.15-0.25 mm | - |
| Via (hole / pad) | 0.3 / 0.6 mm | 0.2 / 0.4 mm |
| Copper to board edge | 0.5 mm | 0.2-0.25 mm |
| Copper to V-cut | 0.5 mm or more | 0.4-0.45 mm |
| Solder mask web | 0.1 mm | 0.075-0.1 mm |
| Silkscreen text | 1.0 mm high, 0.15 mm line | 0.8 mm / 0.13 mm |

Use generous rules everywhere and tighten them **only where needed** (for example inside a BGA region). Tight rules lower yield.

Net classes worth creating: `Default`, `Power`, `HighCurrent`, `50R`, `USB_90R`, `ETH_100R`, `Analog`, `HV`. Each carries width, clearance, via type, and allowed layers.

## 6. Routing order

1. **Switching-regulator hot loops** and gate drives (mostly copper shapes).
2. **RF and antenna feed.**
3. **Decoupling and plane connections**: every power and ground pin gets its via now.
4. **Highest-speed differential pairs**: PCIe, USB 3, SATA, gigabit Ethernet, HDMI, MIPI. Toradex gives nearly this order.
5. **Memory buses.**
6. **Clocks**, then crystals if not already done during placement.
7. **Sensitive analog.**
8. **USB 2.0, SDIO, parallel buses.**
9. **Power distribution** beyond the planes.
10. **Low-speed signals** last, taking the longest detours.

## 7. Routing technique

- **Keep a solid ground reference** under every signal layer. Before crossing anything, look at the plane below.
- On a two-signal-layer board, route **mostly horizontal on one layer and vertical on the other**. If two signal layers are adjacent with no plane between, make them orthogonal.
- Keep traces **short and direct**. Use two 45° bends instead of one 90° bend. This is mostly about manufacturing habit and compactness: a 90° corner has little electrical effect below several GHz. It does matter for RF, multi-gigabit pairs and high voltage.
- Use the space you have. Spreading traces apart costs nothing and lowers crosstalk.
- **No stubs** on fast nets. Route through pads (daisy-chain) instead of branching. Place test points *on* the trace.
- Enter pads straight along their long axis, and avoid acute angles.
- Neck down at fine-pitch pins, then widen as soon as possible.
- Two parallel 0402 pads joined directly should be connected with a short trace **outside** the pads, not a solid block between them. That helps inspection and avoids solder bridging that looks like a fault.
- Do not route signals under inductors, crystals, transformers or antennas.
- Do not let a dense row of vias carve a **slot** in a plane. Spread vias so that copper flows between their anti-pads.

> **Autorouters**
>
> They satisfy clearance rules, not return paths. Use them, if at all, for slow nets after you have hand-routed and locked everything that matters.

## 8. Vias

| Purpose | Suggested via (hole/pad) | Notes |
|---|---|---|
| Signal | 0.3/0.6 or 0.2/0.45 mm | One or two per fast net |
| Power | 0.3/0.6 mm, several in parallel | Plan on ≤0.5-1 A each |
| Thermal | 0.3 mm hole, ~1.0-1.2 mm pitch | See the `pcb-thermal` skill |
| Ground stitching | 0.3/0.6 mm | At layer changes, along edges, around RF |

- A via in a surface-mount pad steals solder unless it is **filled and capped**. Thermal pads with small holes are the common exception.
- Keep vias at least ~0.3 mm from pads with solder mask between, or the solder wicks away.
- Give **each** decoupling capacitor and ground pin its own via. Shared vias share noise.
- Via current ratings vary between sources: AN-1149 uses 0.2 A per via for switching paths, Toradex and another TI note use 1 A, and SLVA959B gives 0.55 A (8 mil) to 0.84 A (12 mil) for 10 °C rise. **Designing for 0.5 A per 0.3 mm via is a safe middle.**

## 9. Copper pours

- With solid inner planes, outer-layer ground pours are optional. If you add them, **stitch them** with vias every 10-20 mm, and along edges. An unstitched pour is a resonator.
- Delete **isolated copper islands** and thin slivers.
- Use **thermal relief** on through-hole and hand-soldered pads that connect to planes. Use **solid** connections for high-current pads, thermal pads and RF grounds.
- Keep pours at least 3× the trace-to-plane height away from controlled-impedance traces unless you calculated the line as coplanar.
- Pull pours back from high-impedance nodes and from under antennas.
- Balance copper between layers to limit warping.

## 10. Common beginner mistakes

| Mistake | Fix |
|---|---|
| Decoupling capacitors in a neat row, far from the pins | Move each to its pin |
| Regulator copied from the schematic arrangement | Copy the datasheet *layout* |
| Two-layer board with traces cutting up the bottom ground | Route on top; only short jumps on the bottom, or use four layers |
| "AGND" and "DGND" planes split, with signals crossing the gap | One plane, partitioned placement |
| Feedback trace under the inductor | Route from the output capacitor on the quiet side |
| USB pair routed as two unrelated thin traces | Calculate the width/gap for 90 Ω |
| Antenna with ground copper beneath | Keep-out on **all** layers |
| No test points, no version text | Add before the board is full |
| Footprint not checked against the datasheet | Print 1:1 and place the real part on it |
| Mirrored connector pinout | Check from the mating side with the real cable |
