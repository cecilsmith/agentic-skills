---
name: pcb
description: >-
  Design or review a printed circuit board layout in any EDA tool: placement,
  routing, stackup, layer count, controlled impedance, trace width, vias,
  decoupling capacitors, ground planes, return paths, crystals, current shunts.
  Use for any PCB layout question or board review. This is the entry point; it
  routes to the pcb-* specialist skills for power, high-speed, analog, RF, EMC,
  high voltage, thermal, flex, BGA, and manufacturing.
license: MIT
metadata:
  version: 0.1.0
---

# PCB layout

This skill decides **what a good layout looks like**. For reading or editing
KiCad files, running DRC, or exporting gerbers, use the `kicad` skill as well.

## How the tree works

This skill holds what every board needs. Specialist knowledge lives in
sub-skills. When a task reaches one of these topics, load that sub-skill before
answering:

| The board or question involves | Load |
| --- | --- |
| Buck, boost, or other switching converter; LDO; half-bridge, motor driver, gate drive, GaN, SiC | `pcb-power` |
| USB, Ethernet, PCIe, HDMI, MIPI, LVDS, SD, SPI, I2C, CAN, RS-485, DDR; differential pairs; length matching | `pcb-high-speed` |
| Op-amp, ADC, DAC, voltage reference, sensor front end, low leakage, microvolts, audio | `pcb-analog` |
| Antenna, Bluetooth, Wi-Fi, GNSS, radar, 50-ohm feed, matching network, radio module | `pcb-rf` |
| ESD, TVS, emissions, immunity, filters, surge, chassis bonding, a failed EMC test | `pcb-emc` |
| Mains, or more than about 50 V; creepage, clearance, isolation barrier | `pcb-high-voltage` |
| More than about 1 W in one part, or 3 A in one net; thermal vias; copper weight | `pcb-thermal` |
| Flexible or rigid-flex circuit, FPC tail, bend radius | `pcb-flex` |
| BGA fanout, via-in-pad, microvias, HDI | `pcb-bga` |
| Fab limits, footprints, solder paste, panels, test points, order files | `pcb-manufacturing` |

To load one, invoke the skill by name. It may be listed with a prefix, such as
`agentic-skills:pcb-rf`. If it is not listed, read `<name>/SKILL.md` inside this
skill's directory, for example `pcb-rf/SKILL.md`. Its `references/` paths are
relative to that sub-skill's own directory.

- Load every sub-skill the board needs, and no others. A motor controller with
  Bluetooth needs `pcb-power`, `pcb-thermal`, and `pcb-rf`.
- For a board review, list the blocks on the board first, then load the matching
  sub-skills. Do not wait for the user to name them.
- When two sub-skills conflict, say so and give the trade-off. Safety spacing
  wins over everything else.

## Rules for every board

1. **Trace the loop.** For each net that matters, follow the current out and
   back. Most layout faults are return-path faults.
2. **Keep an unbroken ground plane next to every signal layer.** No fast trace
   crosses a gap in its reference plane.
3. **Do not split ground** into analog and digital halves. Separate the circuits
   by placement. Split only for safety isolation, very large low-frequency
   currents, or a vendor design that requires it.
4. **Edge rate decides what is fast**, not clock frequency. A 1 MHz clock with
   1 ns edges is a fast net.
5. **Place before you route.** Fixed parts, then power stages, main ICs, their
   capacitors, then the rest. Review placement before routing starts.
6. **Decoupling goes at the pin**, with short, wide connections and its own
   ground via. Loop inductance matters more than the capacitor value.
7. **Fix the stackup first.** Trace widths for impedance are meaningless without
   the dielectric height.

## Which source wins

Safety standard, then the component's datasheet and evaluation board, then the
fabricator's rules, then this skill.

- Ask for or look up the datasheet's layout section before giving part-specific
  advice.
- Never present a spacing figure from this skill as proof of mains safety.
- Several figures are unconfirmed or disputed between vendors.
  `references/sources.md` lists them. Say so when an answer rests on one.

## Quick numbers

Starting points for FR-4 with 1 oz copper. The references give the conditions.

| Quantity | Value |
| --- | --- |
| Copper resistance | 0.5 mΩ per square |
| Trace for 1 A at 10 °C rise | 0.3 mm outer, 0.8 mm inner |
| 0.3 mm via | ~1.3 nH, ~1-1.5 mΩ, plan 0.5 A |
| Signal delay | 6 ps/mm outer, 7 ps/mm inner |
| Treat as a transmission line when longer than | 25 mm per ns of rise time |
| 50 Ω outer trace | ~0.35 mm at 0.2 mm height, ~0.18 mm at 0.1 mm |
| Spacing between fast nets | 3× height minimum, 5× preferred |

## Where to look

| Task | Read |
| --- | --- |
| Explain why a rule exists; inductance, return current, crosstalk, termination | `references/fundamentals.md` |
| Floorplan, place, set design rules, choose routing order, use vias and pours | `references/placement-and-routing.md` |
| Choose layer count, stackup, material, or impedance widths | `references/stackup.md` |
| Choose and place capacitors, design a power network, use ferrite beads | `references/decoupling.md` |
| AGND and DGND, chassis, stitching, connector grounds, two-layer grounding | `references/grounding.md` |
| Crystal, current shunt, touch sensor, battery, LED, MEMS; automotive, medical, wearable, and other special boards | `references/special-circuits.md` |
| Review a layout | `references/review-checklist.md` |
| Check how far to trust a number, or cite its source | `references/sources.md` |

Load a reference when the task reaches it, not before.

## Answering

- **Review:** gather the inputs listed under "How to review" in
  `references/review-checklist.md`, work through that checklist, then the
  checklists of the loaded sub-skills. Group findings as blocker, defect, or
  improvement. Each names the part, net, or location, the consequence, and the
  fix. "Improve grounding" is not a finding. "USB_DP crosses the slot in L2
  below J3, so its return detours 12 mm; move the via row" is. End by saying
  what you checked, what you could not check, and why.
- **Design:** state the assumptions that set the numbers (stackup, current, edge
  time, voltage). Ask only for those that would change the answer.
- **Limits:** DDR4 and faster memory, links at 8 Gbit/s and above, millimetre
  wave, and certified mains products need simulation, measurement, or a
  qualified reviewer. Say so instead of implying that rules are enough.
