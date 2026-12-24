# DFM, Assembly and Test

> **Summary**
>
> - Design to the fabricator's **comfortable** rules, not its limits.
> - **Verify every footprint** against the datasheet. Wrong footprints and pinouts cause more respins than signal integrity.
> - Keep ceramic capacitors away from break lines, screws, and connectors, and **parallel to the break line**.
> - Provide test points, fiducials, tooling holes, version text, and polarity marks.
> - Inspect the final output files in an **independent viewer**.

## 1. Fabricator limits compared

Published capabilities, as read in December 2026. They change: check before ordering.

| | JLCPCB | OSH Park (4-layer) | PCBWay | Eurocircuits |
|---|---|---|---|---|
| Trace/space, 1 oz | 0.10 mm (2L), 0.09 (multilayer) | 5 mil (0.127) | 0.10 mm | - |
| Trace/space, 2 oz | 0.16 / 0.15 mm | - | 7 / 8 mil | - |
| Minimum drill | 0.15 mm (0.2 preferred) | 10 mil (0.254) | 0.15 mm (≥0.20 normal) | - |
| Via pad / annular ring | Hole + 0.1 mm (0.15 preferred) | 4 mil ring | 0.15 mm ring | - |
| Copper to routed edge | 0.2 mm | 15 mil (0.38) | 0.25 mm | 0.25 outer, 0.40 inner |
| Copper to V-cut | 0.4 mm | - | - | 0.45 mm |
| Solder mask web | 0.10 mm | 4 mil | 4 mil | 0.075 mm |
| Silkscreen line / height | 0.15 / 1.0 mm | 5 mil line | 0.15 / 0.8 mm | - |

**Safe universal set** (the one rule set the `pcb` and `kicad` skills also use): 0.15 mm trace/space, 0.3 mm drill with 0.6 mm pad (0.15 mm ring), 0.5 mm copper to routed edge or V-cut, 0.1 mm mask web, silkscreen 1.0 mm high with 0.15 mm line. Use it everywhere and tighten **only where needed**, such as inside a BGA region: tight rules lower yield.

## 2. Fabrication pitfalls

| Issue | Rule |
|---|---|
| **Aspect ratio** (thickness / drill) | ≤8:1 normal, 10:1 advanced. 1.6 mm board: ≥0.2 mm drill |
| **Annular ring** | ≥0.125-0.15 mm. Use teardrops on small rings |
| **Hole tolerance** | Plated ±0.08 mm typical. Press-fit needs ±0.05 mm |
| **Pin holes** | Finished hole = maximum lead diameter + 0.2-0.3 mm |
| **Slots** | ≥0.5-0.8 mm wide plated, ≥1.0 mm unplated |
| **Inside corners** | Milling radius ≥0.5-1.0 mm (Eurocircuits ≥1.0) |
| **Acid traps** | Avoid acute angles (<90°) between traces |
| **Slivers** | Remove copper or mask features <0.1-0.15 mm |
| **Copper balance** | Similar copper on both sides and across layers; add thieving |
| **Hole to hole** | ≥0.25 mm wall to wall (≥0.5 mm for different nets under HV) |
| **Castellations** | ≥0.5 mm holes (JLCPCB), on the outline, declared in the order |
| **Drill to copper, inner** | ≥0.2 mm |

## 3. Surface finish

| Finish | Good for | Drawbacks |
|---|---|---|
| HASL (lead-free) | Cheap, robust, hand soldering | Uneven: not for ≤0.5 mm pitch or BGA |
| **ENIG** | Default. Flat, long shelf life | Slightly brittle; lossy at mmWave |
| OSP | Flat, cheap, good joints | Short shelf life, limited reflows, poor for probing |
| Immersion silver | RF and high-speed | Tarnishes |
| Immersion tin | Press-fit | Whiskers, shelf life |
| ENEPIG | Wire bonding | Cost |
| Hard gold | Edge connectors, contacts | Not for soldering |

## 4. Footprints

> **Check every one**
>
> 1. Compare with the datasheet's land pattern: pad size, pitch, **total span**, row spacing.
> 2. Is the drawing a **top view or bottom view**? Connectors and transistors often show the bottom.
> 3. Pin 1 position and numbering direction.
> 4. Exposed pad's size and net.
> 5. Print 1:1 and lay the part on it.
> 6. Mating connectors: check pin 1 *with the cable plugged in*.

- IPC-7351 has three density levels: **A (most)** for hand soldering or vibration, **B (nominal)** default, **C (least)** for dense boards.
- Typical errors: SOT-23 pin order for transistors, mirrored FFC, wide vs narrow SOIC, metric vs imperial 0603, electrolytic polarity, LED cathode mark, wrong USB-C variant.
- Include courtyards and 3D models, and check collisions with the enclosure.

## 5. Component spacing

| Between | Minimum | Comfortable |
|---|---|---|
| Small passives (0402/0603) | 0.2-0.25 mm | 0.5 mm |
| Small passive to IC | 0.5 mm | 1.0 mm |
| IC to IC | 1.0 mm | 2 mm |
| BGA to others | 2-3 mm | 5 mm (rework) |
| Any part to board edge | 1-3 mm | 5 mm |
| SMD to through-hole pad (wave or selective) | 3 mm | 5 mm |
| Tall next to short part | Height difference | For inspection and rework |

These are general practice. Ask your assembler for its rules.

## 6. Cracked ceramic capacitors

Board flexing cracks MLCCs beneath their terminations. The crack is invisible and fails as a **short** later. Main causes: separating panels, tightening screws, inserting connectors.

- **Distance** from edges, screws, connectors: ≥5 mm (Vishay, Knowles); Murata ~10 mm near stress points.
- **Orientation**: long side **parallel to the break line** (Murata). One blog argues the reverse. Murata's own strain tests support parallel.
- **Slot** between the part and the break line: greatly reduces stress (~50% or more).
- Prefer smaller sizes (≤0805). 1206 and larger crack most readily.
- **Soft-termination** or open-mode parts across power rails, particularly on batteries and automotive supplies, or two capacitors in series.
- Separate panels with a router or a V-cut machine. **Never by hand.**

## 7. Solder paste and mask

- **Mask expansion**: 0.05 mm per side typical; 0.05-0.07 mm around QFN pads.
- **Mask web** between pads ≥0.1 mm. If not possible, gang the opening.
- **Tent vias** near pads. In-pad vias: filled and capped.
- **Stencil** thickness: 0.12-0.125 mm default, 0.10 mm for 0.4 mm pitch. Area ratio (opening area / wall area) ≥0.66.
- **Exposed pads**: windowed, 50-70% coverage.
- Reduce paste ~10-20% on fine-pitch QFN pads if bridging occurs.

## 8. Reflow and wave soldering

- **Tombstoning**: small parts with uneven thermal connection. Make both pads thermally equal.
- **Heavy parts on the bottom** may fall during second reflow. Put them on top or glue them.
- **Wave soldering**: SOICs aligned with travel direction, with solder thieves; small parts perpendicular; no fine pitch.
- Moisture-sensitive parts: bake.
- Hand assembly: use level A footprints, 0603 or larger, extended pads for QFN, and thermal reliefs.
- Keep polarised parts the same way round.

## 9. Fiducials and tooling

- **Global fiducials**: three, at asymmetric corners. **1.0 mm** bare copper dot, with ≥2-3 mm mask opening. No copper changes beneath.
- **Local fiducials**: two diagonal, for ≤0.5 mm pitch and large BGAs.
- ≥3-5 mm from the panel edge (Cadence cites 4.75 mm plus the clearance).
- All the same size and finish.
- **Tooling holes**: 2-4 mm unplated, in the rails; ask your assembler (published values differ).

## 10. Panelization

| Method | Use |
|---|---|
| **V-score** | Straight lines, full panel width. Copper ≥0.4-0.5 mm away, parts ≥3-5 mm |
| **Tab-route with mouse bites** | Irregular outlines. 0.5 mm holes, ~0.8 mm pitch, 5 per tab |
| **Solid tabs** | Heavy boards, cut by router |

- Rails: ≥5 mm on two opposite sides, with fiducials and tooling holes. (JLCPCB ≥3 mm; 5 mm for its assembly line.)
- Panel size ~100-250 mm. Stiff enough not to sag in the oven.
- Tabs away from ceramic capacitors, connectors overhanging, and antennas.
- For prototypes, let the assembler build the panel.

## 11. Test and bring-up

**Bring-up aids** (always):
- Test point for **every supply rail**, with several grounds near them (loops for clips).
- 0 Ω links or solder jumpers in each rail, so that sections can be powered separately and the current measured.
- LEDs for power and status.
- Debug port, UART, boot pins, reset button.
- Spare GPIO on a header, optional pull-up/down footprints, 0 Ω options for uncertain choices.
- For fast signals, a coax or tip-and-barrel probe point.

**Production test**:
- Pads ≥1.0 mm (0.8 mm minimum), pitch ≥2.54 mm preferred (100 mil probes), 1.27 mm minimum. All on one side.
- Distance from parts: Sierra gives $0.29\times h + 0.7$ mm for a part of height $h$.
- One for each net if in-circuit test is planned. Otherwise programming, supplies, and key signals.
- Not on high-speed pairs or sensitive nodes.
- **JTAG boundary scan** covers BGA connections without test points.

## 12. Silkscreen

- Board name, **version**, date, your organisation, space for a serial number.
- Reference designators ≥0.8-1.0 mm high, readable from at most two directions, not on pads or vias.
- Pin 1, polarity, LED cathodes, connector names **and pin functions**, voltage and current ratings.
- Jumper functions.
- Safety warnings by high voltage and battery connectors.
- WEEE/CE/FCC marks if applicable.

## 13. Output files

- Gerber X2 or RS-274X (or **ODB++ / IPC-2581**) for all layers: copper, mask, paste, silkscreen, outline.
- Drill files: plated and unplated separate, with slots.
- **IPC-356 netlist**, so the fabricator can check connectivity.
- Pick-and-place (centroid) file, with rotations checked.
- **BOM** with manufacturer part numbers and permitted alternatives, plus DNP entries.
- Assembly drawing (PDF) with polarity.
- **Fabrication drawing**: stackup, material ($T_g$, CTI), thickness, copper, finish, mask colour, impedance table, filled vias, IPC class (2 standard, 3 high reliability), tolerances, UL marking.

Then:
1. Re-run DRC with **refilled pours**.
2. Open the files in an independent viewer. Look at **each layer alone**.
3. Check mask openings, inverted planes, text on the correct side, drill alignment, outline closed.
4. Check assembly preview for rotations.
5. Archive the exact files sent, tagged in version control.

## 14. Cost drivers

Highest to lowest, roughly: HDI/lamination cycles → layer count → special laminate → board area and panel use → filled vias → drills <0.2 mm → fine lines <0.1 mm → heavy copper → impedance control → finish.

Assembly: number of **unique parts**, two-sided assembly, hand-soldered through-hole parts, non-stock parts.

## 15. Checklist

- [ ] Rules set to the fabricator's normal, not extreme, capability
- [ ] Every new footprint verified on paper
- [ ] Capacitors ≥5 mm from break lines, oriented parallel
- [ ] Fiducials, tooling holes, rails
- [ ] Test points on every rail
- [ ] Version and polarity on the silkscreen
- [ ] Exposed pads windowed, vias tented
- [ ] BOM matches schematic; all parts in stock, not end-of-life
- [ ] Gerbers inspected independently
- [ ] Fabrication notes complete
