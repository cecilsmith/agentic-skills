# High Voltage and Isolation

> **Summary**
>
> - **Clearance** is distance through air; **creepage** is distance along a surface. Both must be met.
> - IPC-2221 spacing makes a circuit *work*. It does **not** make it safe to touch. Mains isolation follows a safety standard (IEC 62368-1, 60601-1, 61010-1, 60335-1...).
> - Keep an isolation gap clear of copper on **every layer**, including beneath the isolator.
> - Slots lengthen creepage, not clearance through air above them.

> **Safety**
>
> Mains and high-voltage circuits can kill. This reference teaches the principles. The spacing figures below come from secondary sources and must be **verified in the current edition of the standard that applies to your product**, and reviewed by a qualified person, before you build.

## 1. Definitions

```text
             clearance (straight line through air)
      ,-----------------------------------.
   [pad A]                             [pad B]
   ===============  board  ====================
      `------- creepage (along the surface) --'
```

| Insulation | Purpose |
|---|---|
| Functional | Circuit operates correctly. No protection from shock |
| Basic | Single level of protection against shock |
| Supplementary | Independent second level, added to basic |
| Double | Basic + supplementary |
| Reinforced | One system equal to double |

A user-accessible low-voltage output from mains normally requires **double or reinforced** insulation.

## 2. What determines the distance

| Factor | Affects | Note |
|---|---|---|
| Working voltage (RMS) | Creepage | Long-term tracking |
| Peak / transient voltage | Clearance | Overvoltage category: OVC II for plug-in equipment, III for fixed installation |
| Pollution degree | Both | PD1 sealed, **PD2 normal indoor**, PD3 industrial or damp |
| Material group (CTI) | Creepage | I ≥600, II 400-599, IIIa 175-399, IIIb 100-174. Ordinary FR-4 is normally **IIIa** |
| Altitude | Clearance | Thin air breaks down sooner. Increase above 2000 m |
| Insulation type | Both | Reinforced creepage is twice basic |

High-CTI laminate (≥600) reduces required creepage. It must be specified when ordering.

## 3. Functional spacing by IPC-2221

Minimum spacing in mm by peak voltage between conductors. *Transcribed from a third-party source (pcb-toolkit), not checked against the published IPC table.*

| Volts | B1 internal | B2 external bare, <3050 m |
|---|---|---|
| 0-15 | 0.05 | 0.10 |
| 16-30 | 0.05 | 0.10 |
| 31-50 | 0.10 | 0.64 |
| 51-100 | 0.10 | 0.64 |
| 101-150 | 0.20 | 0.64 |
| 151-170 | 0.20 | 1.25 |
| 171-250 | 0.20 | 1.25 |
| 251-300 | 0.20 | 1.25 |
| 301-500 | 0.25 | 2.50 |
| >500, add per volt | 0.0025 | 0.005 |

The source's B4 column (external, with solder mask or other permanent coating) disagreed with another reproduction of the table at several rows, so it is left out. Take B4 from the standard itself.

For component leads and terminations, use the standard's own A6 and A7 columns as well.

**Example.** 600 V on inner layers: $0.25 + 100\times0.0025 = 0.50$ mm. On bare outer copper: $2.5 + 100\times0.005 = 3.0$ mm.

Above 3050 m, bare external spacing grows sharply (for example 6.4 mm at 171-250 V).

## 4. Functional spacing by IPC-9592

For power converters, more conservative at low voltages:

| Peak voltage | Spacing |
|---|---|
| <15 V | 0.13 mm |
| 15-30 V | 0.25 mm |
| 30-100 V | $0.1 + 0.01\,V$ mm |
| ≥100 V | $0.6 + 0.005\,V$ mm |

**Example.** 48 V → 0.58 mm. 400 V → 2.6 mm. This is a sound default for functional spacing in power electronics.

## 5. Safety spacing for mains

Use these for **planning only**, then confirm.

| Case (≤250 V RMS, PD2, material group IIIa) | Creepage |
|---|---|
| Basic insulation | 2.5 mm |
| Reinforced / double | 5.0 mm |

Origin: a Power Integrations note giving 2 × 2.5 mm for 250 V RMS, PD2, group III. The tables of IEC 62368-1 itself were not checked. Clearances depend on the overvoltage category and are often between 1.5 and 4 mm for the same equipment.

**Practical planning values** (common engineering practice, with margin):
- Mains primary to accessible secondary: **≥8 mm** creepage and clearance where you can. This also fits wide-body isolators and optocouplers.
- Mains to protective earth: ≥4 mm.
- Line to neutral before the fuse: ≥3 mm.
- **Medical** (IEC 60601-1) patient protection requires more, often 8 mm at 250 V.

## 6. Laying out an isolation barrier

1. Draw the barrier on the board as a **keep-out on all layers**, as wide as the largest required distance.
2. Only rated parts cross it: isolators, optocouplers, transformers, Y capacitors.
3. No traces, pours, planes, vias, silkscreen metal, test points, fiducials, or mounting hardware within it.
4. Check distances from the barrier to **screws, standoffs, heatsinks** and enclosure metal as well.
5. Round copper corners near the gap.
6. Mark the barrier on the silkscreen, with a warning symbol.
7. Set the CAD rule by net class: `HV` to `LV` = the required distance. Most tools check clearance only. **Measure creepage by hand** or with a creepage tool.

```text
   PRIMARY copper        |<---- >= 8 mm ---->|       SECONDARY copper
   (all layers)       [ isolator spans the gap ]     (all layers)
                         |  nothing here     |
                         |   ==== slot ====  |   <- optional, beneath the part
```

## 7. Slots

- A slot forces surface paths to go around, which **extends creepage**. Clearance is still the straight line through air, so a slot does not help there.
- Minimum slot width to count is typically **1 mm** at PD2.
- When a groove or slot counts, creepage follows its walls. TI SLLA284's relation for a groove: existing creepage + width + 2 × depth must meet the requirement.
- Extend the slot beyond the ends of the part's pads. Otherwise the path simply goes around the end.
- Slots weaken the board. Keep ceramic capacitors away from their ends.

## 8. Inner layers

- Inside the laminate there is no creepage or clearance in the usual sense: the rule is **distance through insulation**, and treatment of cemented joints. Many standards require ≥0.4 mm for reinforced solid insulation through a layer, or multiple thin layers with testing.
- IPC-2221 internal spacing (B1) is for function, not for safety.
- For planning, use the **same gap on inner layers** as outside unless the standard explicitly permits less.
- **Stitching capacitance**: some designs overlap primary and secondary planes on inner layers to provide a low-inductance return for the isolator's common-mode current, which lowers emissions. It is only allowed if the layer thickness meets the safety standard. Otherwise use a safety-rated Y capacitor.

## 9. Isolator parts

- **Digital isolators and isolated gate drivers**: 100 nF at each side's supply, within ~2 mm. Solid ground on each side **up to, but not beneath** the part.
- **Optocouplers**: keep the base pin (if present) trace minimal. Choose a wide-lead package for 8 mm.
- **Isolated DC/DC modules**: strong common-mode noise. Input and output capacitors at the pins, no overlap of the planes, footprint for a Y capacitor.
- **Transformers**: pins on opposite sides, no copper beneath the winding. Check pin-to-core-to-pin distances.
- **Y capacitors**: class Y1/Y2 as the insulation requires, with their own creepage. Total leakage current is limited by the standard.
- **Resistor chains** across the barrier or for HV dividers: several in series, so that no single resistor exceeds its voltage rating (0805 ~150 V, 1206 ~200 V typical).

## 10. High-voltage practice

- **Rounded pads and traces**, no sharp points. Field concentrates at corners. Relevant above ~1 kV.
- **Corona**: above ~2-3 kV in air. Potting, coating, larger radii.
- **Conformal coating** lets some standards treat the board as PD1, if the coating is qualified and tested.
- **CAF** (conductive filaments growing along glass fibres between vias): stagger HV via rows, increase hole-to-hole spacing to ≥0.5-0.8 mm, and choose CAF-resistant laminate.
- Clean flux residue: it lowers surface resistance.
- **Discharge**: bleeder resistors across HV capacitors. Mark the test points. Leave space for the probe's insulation.
- Keep high $dv/dt$ HV nodes small.
- Layers in order of potential, so that adjacent layers differ as little as possible.

## 11. Mains input section

Physical order along the board edge:

**Inlet → fuse (in Line) → MOV (after the fuse) → X capacitor + bleeder → common-mode choke → X/Y capacitors → rectifier → bulk capacitor**

- Fuse as near as possible to the inlet. Everything before it carries unlimited fault current.
- Follow one direction. Input and output of the filter must not be adjacent.
- Earth: a wide, direct connection to the inlet's earth terminal and chassis. Not shared with functional ground.
- Traces for line and neutral sized for the fuse's fault conditions, not just running current. ≥2-3 mm for a few amps.
- Relay and triac outputs: rated spacing across the open contacts too.
- Heavy parts on the mains side are glued or mechanically retained.
- Print fuse rating and HV warnings on the silkscreen.

## 12. Checklist

- [ ] Applicable standard, insulation type, pollution degree, OVC, altitude, and CTI written down
- [ ] Required creepage and clearance per barrier computed from the standard
- [ ] Barrier drawn on all layers, including inner planes
- [ ] Creepage measured around every part body, slot and screw
- [ ] Nothing beneath isolators or transformers
- [ ] Slots ≥1 mm wide and long enough
- [ ] Fuse first; earth bond wide
- [ ] Resistors' voltage ratings respected
- [ ] Bleeders on HV capacitors
- [ ] CTI on the fabrication drawing
- [ ] Reviewed by someone qualified, and hipot test planned
