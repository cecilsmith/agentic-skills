# HDI and BGA

> **Summary**
>
> - Ball pitch decides the technology: ≥0.8 mm is easy, 0.65 mm is tight, ≤0.5 mm normally needs via-in-pad or microvias.
> - Plan the **escape** (layers per rows of balls) before fixing the stackup.
> - Fan out in **quadrants**, so that open channels remain for power and ground current.
> - A via in a pad must be **filled and capped**.
> - Microvias: depth ≤0.75× diameter, and staggered rather than stacked.

## 1. Technology by pitch

| Pitch | Escape method | Cost |
|---|---|---|
| 1.27, 1.0 mm | Dogbone, 0.25-0.3 mm drills, 1-2 traces between vias | Standard |
| 0.8 mm | Dogbone, 0.2-0.25 mm drills, 0.1-0.125 mm traces | Standard, fine |
| 0.65 mm | Dogbone with 0.15-0.2 mm drills, or via-in-pad | Advanced |
| 0.5 mm | Via-in-pad or microvias, 0.075 mm traces | High |
| 0.4 mm and below | Microvias, often two levels (HDI) | Highest |

**Partially populated** BGAs and chips with only 2-3 rows of balls are far easier than the pitch suggests. Look at the ball map.

## 2. Pads

IPC-7351 land sizes for collapsing solder balls (Hausherr / PCB Libraries):

| Ball diameter | Land diameter (range) |
|---|---|
| 0.60 mm | 0.45 mm (0.50-0.40) |
| 0.50 mm | 0.40 mm (0.45-0.35) |
| 0.45 mm | 0.35 mm (0.40-0.30) |
| 0.40 mm | 0.30 mm (0.35-0.25) |
| 0.30 mm | 0.25 mm (0.25-0.20) |
| 0.25 mm | 0.20 mm (0.20-0.17) |

- **NSMD** (non-solder-mask-defined): mask opening larger than the copper. Preferred: accurate, and the solder grips the pad's edge.
- **SMD** (mask-defined): better resistance to pad cratering and tearing, used for corner balls in drop-prone products and very fine pitch.
- Do not mix types within one part without reason. Large pours connecting balls make them mask-defined by accident. Connect with a trace instead.

## 3. Dogbone fanout

```text
     O     O     O     O         O = ball pad
      \     \     \     \        o = via, in the centre of four pads
       o     o     o     o
     O     O     O     O
```

Via sizes that fit between balls (same source):

| Pitch | Via pad / hole | Trace width between vias |
|---|---|---|
| 1.27 mm | 0.635 / 0.30 mm | 0.127 mm |
| 1.0 mm | 0.50-0.55 / 0.25 mm | 0.10-0.20 mm |
| 0.8 mm | 0.45-0.50 / 0.20-0.25 mm | 0.10-0.125 mm |
| 0.65 mm (via-in-pad) | 0.40 / 0.15 mm | 0.10 mm |
| 0.5 mm (via-in-pad) | 0.275 / 0.15 mm | 0.075 mm |

- **Quadrants**: fan top-left balls up-left, top-right up-right, and so on. A **cross-shaped channel** without vias stays open in the centre, for routing and unbroken planes.
- Outer two rows leave on the **top layer** without vias.
- Tent dogbone vias on the BGA side.
- Place the part on a grid related to its pitch, so vias lie centrally.
- Check that anti-pads **do not merge**: at 1.0 mm pitch with 0.7 mm anti-pads, 0.3 mm of plane remains.

## 4. How many layers

$$
N_{\text{signal}} \approx \frac{\text{signal rows to escape}}{\text{rows per layer}}
$$

One trace between vias gives about 1 row per inner layer in addition to the outer row, so ~2 rows on top and ~1-2 per inner layer. A fully used 20 × 20 BGA has 10 rows from edge to centre, of which the inner ones are mostly power and ground.

Quick method: count **signal balls only**, and assign each row to a layer in a spreadsheet or colour map before starting.

**FPGAs and large processors**
- Assign FPGA I/O **after placement**, together with the layout, so buses leave without crossing.
- Respect bank voltages. Keep one interface in one bank group, and point transceiver banks towards their connectors.
- Design the PDN by simulation or the vendor's spreadsheet, with remote sensing on the core rail.
- Plan the work in this order: escape, DDR, power, then the rest. See the `pcb-high-speed` skill.

## 5. Via-in-pad

- **Open via in a BGA pad**: solder drains, leading to opens or voids. Not allowed.
- **Filled and plated over** (IPC-4761 type VII, "VIPPO"): flat surface. Non-conductive epoxy is normal.
- Shortest connection, excellent for decoupling and thermal transfer.
- Mixing VIPPO and dogbone pads beneath one large BGA can cause uneven heating and joint separation in later reflow. Ask your assembler.
- Some low-cost fabricators now offer it cheaply on 6+ layers. Check before choosing HDI.

## 6. HDI structures

| Notation | Meaning |
|---|---|
| 1+N+1 | One microvia layer on each side |
| 2+N+2 | Two sequential microvia layers per side |
| Any-layer (ELIC) | Microvias between all layers (phones) |

| Via | Connects | Typical size |
|---|---|---|
| Through | All layers | 0.2-0.3 mm drill |
| Blind | Outer to inner | Mechanical or laser |
| Buried | Inner to inner | 0.2-0.25 mm |
| Microvia | Adjacent layers (depth ≤0.25 mm) | 0.1 mm laser |

- Each **lamination cycle** raises cost and time by a large step. 1+N+1 suits most 0.5 and 0.4 mm parts.
- L1 signal, L2 **ground**, microvia L1-L2 or L1-L3: putting ground on L2 lets all ground balls drop directly.
- Alternatively, put ground on L1 and routing on L2 to use L1 as shield, as in phones.
- Dielectric for microvias: 60-80 µm.

## 7. Microvia reliability

- **Aspect ratio** (depth : diameter) ≤0.75:1.
- **Staggered** microvias are more reliable than **stacked** ones. Stacks crack at the interface during reflow.
- If stacked: maximum two levels, copper filled, and **not on top of a buried mechanical via**.
- Capture pad: hole + ~0.15-0.2 mm.
- Request reflow simulation testing (IPC-TM-650 2.6.27) for critical products.

## 8. Power and decoupling under a BGA

- Via anti-pads perforate the planes. Look at the *narrowest total copper* feeding the core supply. Calculate its resistance.
- One via per power and ground ball where possible.
- Place 0201/0402 capacitors on the opposite side, between vias, across a power-ground pair of vias.
- Bulk capacitors around the perimeter on the side where power enters.
- Alternate power and ground vias to lower inductance.

## 9. Assembly concerns

- Keep ≥3-5 mm around a BGA free of tall parts for rework nozzles.
- Two or three local fiducials for pitch ≤0.5 mm.
- Silkscreen outline and pin-1 mark visible after assembly.
- **X-ray** is the only joint inspection. Avoid large parts exactly on the opposite side.
- Avoid BGAs near board edges, screws, and flexing areas. Underfill or corner glue for drop resistance.
- Warpage limit for boards with BGAs: ≤0.75% (IPC class 2 for surface mount), and less for large ones.
- Surface finish must be flat: ENIG or OSP, not HASL.

## 10. Avoiding HDI

1. Choose a package with larger pitch, if offered.
2. Route only the balls you need. Depopulate unneeded vias.
3. Use pin multiplexing to put your signals on outer rows.
4. Use finer rules (0.09 mm) only beneath the chip.
5. Ask about 0.15 mm drills and VIPPO.
6. Use a system-on-module.

## 11. Checklist

- [ ] Escape plan by row and layer
- [ ] Land size from the *chip vendor's* recommendation
- [ ] NSMD pads, no accidental mask-defined ones
- [ ] Quadrant fanout, open cross channel
- [ ] Planes not cut by anti-pads
- [ ] In-pad vias specified filled and capped
- [ ] Microvia aspect ratio and stagger
- [ ] Decoupling underneath with short vias
- [ ] Fiducials and rework room
