# Review Checklist

> **Summary**
>
> Do gate A before placing, B **before routing**, C after routing, and D before ordering. Specialist blocks (E) apply only if the board has that circuit. Mark items that do not apply as *n/a* with a reason.

## Top ten

If you have ten minutes, check these:

1. [ ] Every footprint and connector pinout verified against its datasheet
2. [ ] Solid ground plane, with no fast trace crossing a gap
3. [ ] Hot loop of each switcher tiny and on one layer
4. [ ] A capacitor at every supply pin, short to both power and ground
5. [ ] Feedback, crystal and op-amp input nodes short and away from noise
6. [ ] ESD protection in line at each connector, with direct ground vias
7. [ ] Current capacity and voltage drop of the main power path
8. [ ] Heat has copper and vias to flow into
9. [ ] Antenna keep-out on all layers
10. [ ] Test points, debug port, version text

## Gate A. Before placement

- [ ] Schematic reviewed; ERC clean
- [ ] Datasheet layout sections and evaluation-board files collected
- [ ] Nets classified: current, voltage, edge time, impedance, sensitivity
- [ ] Mechanical data imported: outline, holes, height limits, connector positions
- [ ] Fabricator and assembler chosen; capability pages read
- [ ] Stackup agreed, layer uses decided
- [ ] Impedance widths calculated for this stackup
- [ ] Net classes and rules entered
- [ ] Safety and EMC standards identified, spacings derived
- [ ] Power budget and thermal estimate done
- [ ] Parts available, and not end-of-life

## Gate B. Placement review

**Floorplan**
- [ ] Noisy, digital, analog, RF regions separated
- [ ] High-current path does not cross quiet areas
- [ ] Connectors grouped; protection next to them
- [ ] Signal flow without doubling back

**Power**
- [ ] Input capacitor (buck) or output capacitor (boost) at the switch pins, same layer
- [ ] Inductors away from analog, antennas, crystals
- [ ] Bulk capacitance at the entry and heavy loads

**ICs**
- [ ] Capacitor for each supply pin; reference capacitor best placed of all
- [ ] Crystals tight to their pins
- [ ] Series termination at drivers, end termination at receivers
- [ ] ICs rotated for minimum crossings

**Mechanical**
- [ ] Ceramic capacitors ≥5 mm from break lines, screws, connectors; parallel to break line
- [ ] Heights and cable access checked in 3D
- [ ] Hot parts spread out; sensitive parts away from heat
- [ ] Space for rework, probing, fiducials, test points

## Gate C. Routing review

**Return paths**
- [ ] Each fast net followed with its reference plane visible
- [ ] No splits, slots, or merged anti-pads beneath fast nets
- [ ] Ground via beside every reference change
- [ ] Fast traces ≥5h from plane edges (≥2.3 mm for multi-gigabit pairs)

**Signals**
- [ ] Controlled nets on the right layers with the right width
- [ ] Differential pairs symmetric, length matched at the mismatch
- [ ] No stubs, no unintended antennas (open-ended traces)
- [ ] Clocks short, spaced, with series resistors
- [ ] Adjacent signal layers orthogonal

**Power and ground**
- [ ] Widths, necks and via counts for maximum current
- [ ] Voltage drop on supply and return
- [ ] Feedback sensed at the right place, away from SW
- [ ] Kelvin connections correct, net ties used
- [ ] Each ground pad and capacitor has its own via
- [ ] Pours stitched; no floating islands or slivers

**Thermal**
- [ ] Via arrays beneath exposed pads
- [ ] Thermal reliefs on hand-soldered parts; solid on power and thermal pads

## Gate D. Release

- [ ] DRC clean with refilled pours; waivers documented
- [ ] Netlist compared with the schematic
- [ ] Silkscreen legible, not on pads; pin 1, polarity, version
- [ ] Mask webs, paste windows, tented vias
- [ ] Fiducials, tooling holes, panel, test points
- [ ] Mounting holes: size, plating, clearance to screw heads
- [ ] 1:1 print with real parts and connectors
- [ ] Fabrication drawing: stackup, impedance, finish, $T_g$/CTI, tolerances, IPC class
- [ ] BOM with part numbers, alternatives, DNP
- [ ] Pick-and-place rotations checked
- [ ] Gerbers and drills checked in an independent viewer
- [ ] Files archived and tagged
- [ ] Second person has reviewed it

## E. Specialist blocks

Each reference below ends with its own checklist.

| If the board has | Load the skill | Checklist in |
|---|---|---|
| Switching regulators | `pcb-power` | `references/switching-regulators.md` |
| Half-bridges, motors, GaN | `pcb-power` | `references/motor-drives-and-gan.md` |
| Multi-gigabit links | `pcb-high-speed` | `references/signal-integrity.md` |
| USB, Ethernet, PCIe, CAN and other buses | `pcb-high-speed` | `references/interfaces.md` (limits, no checklist) |
| DDR | `pcb-high-speed` | `references/ddr.md` |
| Precision analog | `pcb-analog` | `references/analog.md` |
| Radio | `pcb-rf` | `references/rf-and-antennas.md` |
| Certification testing, external connectors | `pcb-emc` | `references/emc-and-esd.md` |
| Over ~50 V, or mains | `pcb-high-voltage` | `references/spacing-and-isolation.md` |
| Over ~1 W or ~3 A | `pcb-thermal` | `references/thermal-and-current.md` |
| Flex | `pcb-flex` | `references/flex-and-rigid-flex.md` |
| BGA | `pcb-bga` | `references/bga-and-hdi.md` |

## How to review

**Gather inputs first.** Ask for what is missing, and say what each gap prevents you from checking:

| Input | Needed for |
|---|---|
| Stackup (layer order, dielectric heights, copper weights) | Impedance, return paths, plane coupling |
| Schematic or netlist | Which nets are fast, high-current, sensitive, or high-voltage |
| Each copper layer separately: source files, Gerbers, or per-layer images | Return paths, gaps under traces, loop areas |
| Datasheets and evaluation-board layouts of regulators, radios, processors | Part-specific rules, which win over this skill |
| Currents, voltages, edge rates, interfaces, standards to meet | Widths, spacing, which sub-skills apply |

For KiCad files, use the `kicad` skill to read the board and run DRC. From screenshots alone you can judge placement and routing shape, but not exact clearances, impedance, or hidden layers: say so.

**Then review:**

1. **One theme per pass**: ground, then power, then each fast bus, then mechanics. Do not look for everything at once.
2. **Look at one layer with its reference plane** beneath it.
3. **Follow nets one by one**, starting with those that could destroy the board.
4. Write each finding as *location, problem, consequence, fix*, with a severity:
   - **Blocker**: the board will not work, is unsafe, or cannot be built.
   - **Defect**: it works poorly, or will need rework or a respin to fix properly.
   - **Improvement**: better margin, cost, or yield.
5. **State the coverage**: which checks you ran, which you could not run and why, and what you did not look at. A review that implies more coverage than it had is worse than a short one.
