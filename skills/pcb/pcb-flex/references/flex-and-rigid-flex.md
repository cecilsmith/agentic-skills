# Flex and Rigid-Flex

> **Summary**
>
> - Decide first: **static** (bent once to install) or **dynamic** (moves in use)? It changes everything.
> - Bend radius: static ≥6-10× thickness for 1-2 layers; dynamic ≥100×.
> - In the bend: traces **perpendicular to the bend line**, evenly spread, curved, staggered between layers. **No vias, pads, parts, or changes in width.**
> - Use hatched ground, coverlay, teardrops, stiffeners under parts and connectors.
> - Talk to the flex fabricator before you route.

## 1. Types and when to use them

| Type | Use |
|---|---|
| Single-sided flex | Cable replacement, dynamic hinges. Most bendable, cheapest |
| Double-sided flex | Signals over ground, moderate density |
| Multilayer flex (3+) | Dense and shielded. Static bends only |
| Rigid-flex | Folded products, no connectors, high reliability. Expensive |
| Flex + rigid boards + connectors | Cheaper alternative for prototypes and low volume |

## 2. Materials

- **Base**: polyimide, 12.5-50 µm. $\varepsilon_r$ ~3.4. Absorbs moisture.
- **Copper**: **rolled annealed (RA)** for dynamic bends, with the grain along the length of the flex. Electrodeposited (ED) is fine for static bends. ½ oz or thinner bends better.
- **Adhesiveless** laminate: thinner, more flexible, better at high temperature. Preferred for dynamic use, rigid-flex, and impedance control.
- **Coverlay**: polyimide + adhesive, cut by laser or die. More durable than flexible solder mask, but openings are larger. Many designs combine both: coverlay in the bend, flexible mask around fine-pitch parts.
- **Stiffener**: FR-4, polyimide or steel.

## 3. Bend radius

Minimum inside radius, as a multiple of total flex thickness (Cadence, citing IPC-2223):

| Construction | Static | Dynamic |
|---|---|---|
| 1 layer | 6× | 100× |
| 2 layers | 6× | 150× |
| 3+ layers | 12× | 200× |

Sources vary: other fabricators advise 10× (1-2 layers), 15-20× (3), 25-30× (4) for static bends. One (NCAB) allows 20-40× for dynamic, which looks optimistic. **Use 10× static and 100× or more dynamic, then confirm.**

**Example.** 0.11 mm single-layer flex: ≥1.1 mm static, ≥11 mm dynamic.

- Outer strain ≈ $t/(2R+t)$. Keep it below 0.3% for dynamic flexing; ~1-2% for a single static bend.
- Bend ≤90° for multilayer. Never fold flat, except for tested single-layer designs.
- Put copper on the **neutral axis** (centre of the thickness). Symmetric construction in the bend: base and coverlay of equal thickness on both sides of a single copper layer.
- Bend zones ≥2.5 mm away from stiffeners, parts and vias.

## 4. Routing in the bend

```text
   GOOD                         BAD
   bend line                    bend line
      :                            :
  ====:====   perpendicular    ====:==\      angled, changing direction
  ====:====   even spacing     ==o=:===\==   via in the bend
  ====:====                    ====:======   traces bunched on one side
```

- Traces **perpendicular** to the bend line and straight through the bend zone.
- Even spacing across the width. Fill empty regions with dummy traces so the strain is even.
- **Stagger** traces on opposite sides. Traces directly above each other form an "I-beam", which is stiff and cracks.
- Constant width through the bend. Change widths outside it, gradually.
- **Curved corners**, never 90° or sharp 45°.
- Wider traces survive better than fine ones. ≥0.15-0.2 mm in dynamic zones.
- Dynamic zone: single copper layer if at all possible.
- Run critical signals in the middle, ground on the outside edges, where tears begin.

## 5. Pads, vias and coverlay

- **Teardrops** on every pad and via.
- **Anchor spurs** ("rabbit ears") on pads, captured beneath the coverlay to prevent lifting.
- Larger annular rings than rigid boards: ≥0.15-0.25 mm. Polyimide moves during processing.
- Coverlay openings ≥0.1-0.15 mm larger than pads on each side. Minimum web ~0.25 mm or more; with fine-pitch parts, gang the openings.
- Plated holes in static areas only. Specify **button plating** (selective plating on pads) for dynamic flex, so the plated copper, which is brittle, does not cover the bend.
- Do not stack vias in flex.

## 6. Outline and tear prevention

- Inside corners radius **≥1.5 mm**, as large as possible.
- End slits with a drilled hole of ≥1.5 mm diameter.
- Copper **tear stops** at inside corners, not connected to circuits.
- Copper ≥0.25-0.5 mm from the edge.
- Allow 2-5% extra length (service loop) so the flex is not under tension once installed.

## 7. Stiffeners and connectors

- FR-4 or polyimide beneath parts, connectors, and test pads. On the side **opposite** the parts.
- **ZIF/FFC tails**: polyimide stiffener giving the total thickness demanded by the connector, commonly **0.30 ± 0.03 mm**. Exact outline tolerance (±0.05-0.1 mm: ask for laser cutting). Contacts exposed on the correct side. Check: contacts up or down? Same-side or opposite-side cable?
- Coverlay overlaps the stiffener by ≥30 mil (0.76 mm). Do **not** end coverlay and stiffener at the same line: it creates a crease.
- Strain relief: a bead of flexible epoxy at the edge of the stiffener.
- Gold finish: ENIG for ordinary ZIF contacts, hard gold for repeated mating. ENIG is brittle, so keep it off bends.

## 8. Impedance and shielding

- Thin dielectric (25-50 µm) makes 50 Ω traces very narrow. A **hatched** ground plane raises the impedance and stays flexible.
- Hatch at 45°. Conductor ≥0.25 mm with openings ≤1.27 mm, or JLCPCB's 0.38 mm line / 0.63 mm gap. The openings should be small compared with the wavelength.
- Hatched planes yield variable impedance: expect ±10% at best. Above ~5 Gbit/s, prefer solid ground outside the bend, or thicker dielectric (75-100 µm).
- Alternatives: coplanar ground on the same layer; silver-ink or **shielding film** (EMI film), which is thin and flexible. Provide coverlay openings to ground it every 10-20 mm.
- Differential pairs with ground traces between them suit camera and display cables.

## 9. Rigid-flex

- Flex layers in the **centre** of the stack, continuing through the rigid parts.
- Even number of layers, symmetric.
- **Loose-leaf / air-gap** construction: with more than 2 flex layers, do not bond them together in the bend. "Bookbinder" construction (progressive lengths) for tight multilayer bends.
- Plated holes ≥0.050 inch (1.27 mm) from the rigid-flex transition; 0.100 inch preferred. Sierra Circuits accepts ≥20 mil.
- Coverlay reaches ~0.025 inch (0.6 mm) into the rigid section. It does not run through the plated holes of the rigid area (acrylic adhesive expands and cracks barrels).
- Epoxy bead along the transition for strain relief.
- No parts or bends within ~1-2.5 mm of the transition.
- Design in MCAD: fold the 3D model and check collisions, bend radius, and the assembly order.
- Panelise flat, with the flex supported by tabs until after assembly.

## 10. Assembly

- **Bake** flex at 100-120 °C for 2-10 hours before soldering. Trapped moisture causes delamination.
- Needs a carrier or stiffener through printing and reflow.
- Parts only on stiffened areas, long axis **parallel to the bend line** (perpendicular to the strain).
- Prefer small, light parts. Underfill BGAs.
- Local fiducials close to parts: flex distorts.
- Hand soldering: low heat. Pads lift easily.

## 11. Special cases

| Case | Guidance |
|---|---|
| Hinges (laptops, printers) | Single layer, RA, neutral axis, 100-200× radius, test to the required number of cycles ×2 or more |
| Wearables | Expect twisting too. Serpentine traces, soft transitions, encapsulation |
| Flex antennas | Adhesive-backed. Keep away from metal. Tune in place |
| Heaters | Even trace meanders, uniform power density (≤~1-1.5 W/cm² unless bonded to a heatsink) |
| Stretchable | TPU substrate, horseshoe-shaped traces. Specialist process |
| Medical implant/catheter | Biocompatible materials, regulatory control |
| High current in flex | Wide, parallel layers outside the bend. Polyimide tolerates heat, adhesive less so |
| Battery flex/BMS | Fuses in copper, nickel tabs, stiffened solder zones |

## 12. Documentation

Include with the order:

- Stackup for each region (rigid, flex, stiffened) with materials, thickness, copper type and grain direction
- Bend locations, angle, inside radius, **static or dynamic and number of cycles**
- Coverlay and mask regions
- Stiffener drawing, material, thickness, adhesive
- Total thickness at ZIF contacts
- Impedance requirements
- IPC-6013 class and use type; design per IPC-2223

## 13. Checklist

- [ ] Static or dynamic decided and stated
- [ ] Bend radius met on the **inside** of each bend
- [ ] No vias, pads, or stiffener edges within 2.5 mm of a bend
- [ ] Traces perpendicular, staggered, uniform, curved
- [ ] Hatched copper in bend zones
- [ ] Teardrops and pad anchors
- [ ] Inside corners ≥1.5 mm radius, tear stops
- [ ] ZIF thickness and contact side confirmed with a paper mock-up
- [ ] Rigid-flex: hole-to-transition distances
- [ ] Paper or 3D-printed mock-up folded into the enclosure
