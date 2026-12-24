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
- [ ] Traces ≥3h (ideally 5h) from plane edges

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

1. **One theme per pass**: ground, then power, then each fast bus, then mechanics. Do not look for everything at once.
2. **Hide everything else.** View one layer with its reference plane.
3. **Highlight nets one by one**, starting with those that could destroy the board.
4. Begin a day after finishing, or give it to someone who did not draw it.
5. Write down findings as *location, problem, consequence, fix*.
6. After bring-up, add each new mistake to this list.
