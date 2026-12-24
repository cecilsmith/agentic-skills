# Thermal and High Current

> **Summary**
>
> - The board is the heatsink. Heat goes chip → pad → vias → planes → air. The **copper area** and the **air** are normally the limits.
> - Rule of thumb: ~**15 cm² of board (both sides copper) per watt** for a 40 °C rise in still air.
> - Thermal pad vias: 0.3 mm holes at ~1.0-1.2 mm pitch, connected solidly to inner and bottom ground.
> - Size high-current copper by **voltage drop and power loss** first, then by temperature rise.
> - For width, use **IPC-2152** when you have its charts or a calculator built on it. The IPC-2221 table here is a conservative fallback: 1 A needs ~0.3 mm outer or ~0.8 mm inner (1 oz, 10 °C).

## 1. The thermal path

$$
T_J = T_A + P\,\theta_{JA}
$$

Values from TI AN-2020:

| Element | Thermal resistance |
|---|---|
| 1 oz copper, sideways | ~71 °C/W **per square** |
| 2 oz copper, sideways | ~36 °C/W per square |
| 0.3 mm via through 1.6 mm board | ~160-260 °C/W depending on plating |
| FR-4, 0.32 mm thick, vertical | ~14 °C/W per cm² |
| Surface to still air | ~1000 °C/W per cm² |

Two lessons: heat crosses a **thin dielectric** over a large area easily, and the surface-to-air step dominates, so spread the heat widely.

> **Datasheet $\theta_{JA}$**
>
> It is measured on a standard JEDEC board, not yours. Use it to compare packages. For estimates from a measured case temperature use $\Psi_{JT}$: $T_J = T_{top} + \Psi_{JT}P$.

## 2. Estimating temperature

**Example.** A regulator dissipates 1 W. $T_A$ = 50 °C, $T_J$ limit 125 °C with 15 °C margin.
- Allowed $\theta_{JA} = (110-50)/1 = 60$ °C/W.
- ROHM simulated a 3 × 3 mm QFN on a four-layer JEDEC board: **58.4 °C/W with thermal vias, 78.8 °C/W without**. With vias it passes (108 °C). Without, it fails (129 °C).

## 3. Copper area

TI AN-2020, still air, copper on both sides:

$$
\boxed{\, A \approx 15.3\ \text{cm}^2 \times P \quad(\Delta T = 40\,^\circ\text{C}) \,}
\qquad
A \ge \frac{500\ ^\circ\text{C·cm}^2/\text{W}}{\theta_{JA}-\theta_{JC}}
$$

| Power | Board area |
|---|---|
| 0.5 W | ~8 cm² |
| 1 W | ~15 cm² |
| 2 W | ~31 cm² |
| 5 W | ~76 cm² (or a heatsink) |

- Airflow can roughly halve this. Enclosures make it worse.
- Four layers improve on two layers by up to ~30%.
- Copper must be **continuous**. A trace cutting through the pour near the hot part blocks heat flow.
- Returns diminish beyond ~25-30 mm from the source.
- Several hot parts share the same area: **add their power**.

## 4. Thermal vias

| Parameter | Recommendation |
|---|---|
| Hole | 0.3 mm (0.2 mm if not filled, and wicking is a problem) |
| Pitch | 1.0 mm (TI) to 1.2 mm (ROHM) |
| Connection | Solid to every ground plane, no relief |
| Plating | 25 µm |
| Bottom side | As large and unbroken a ground pour as possible |

- One 0.3 mm via is ~160-260 °C/W, so 9 in parallel are ~18-29 °C/W, and 16 are ~10-16 °C/W.
- Going beyond a full array under the pad gives little. Additional vias just outside the pad help a bit.
- **Solder wicking**: small holes (≤0.3 mm), tent on the opposite side, or fill and cap (IPC-4761 type VII). Filled and capped is best, and costs more.
- TI calculates that plating vias completely shut lowers their resistance considerably but is usually not worth the cost.

## 5. Exposed-pad footprints

- Land the same size as the chip's pad.
- Stencil: divide the aperture into **windows** covering ~50-70% of the pad, so that gas escapes and the part does not float. Place vias between the windows where possible.
- Voids in the thermal joint: TI SLUA271 sets a limit of 50% and finds little thermal gain below 25%. Check by X-ray.
- ≥0.2 mm between centre pad and leads.
- Check **which net** the pad connects to. Often GND, but sometimes VIN, −VOUT, SW or a drain.

## 6. Arranging hot parts

- Spread hot parts out. Do not cluster.
- Put them near board edges that have airflow or chassis contact, but not on the extreme edge, where the copper is only on one side.
- Vertical boards: hot parts at the **top**, so they do not heat others. With a fan: hot parts downstream of sensitive ones.
- Keep electrolytic capacitors (life halves per 10 °C), crystals, references and batteries away.
- To isolate a sensor thermally: slots around it, thin traces, no plane beneath.
- Tall parts must not block airflow to hot ones.

## 7. Trace width for current

**Which standard.** IPC-2152 is the modern, measured standard: use it when you have its charts or a calculator built on it. IPC-2221A, tabulated below, is older and conservative, so it is a safe fallback when IPC-2152 data is not at hand.

IPC-2221A: $I = k\,\Delta T^{0.44}A^{0.725}$, $A$ in mil², $k = 0.048$ outer, 0.024 inner. Computed widths in mm, 1 oz copper:

| Current | Outer, 10 °C | Outer, 20 °C | Inner, 10 °C | Inner, 20 °C |
|---|---|---|---|---|
| 0.5 A | 0.12 | 0.08 | 0.30 | 0.20 |
| 1 A | 0.30 | 0.20 | 0.78 | 0.51 |
| 2 A | 0.78 | 0.51 | 2.0 | 1.3 |
| 3 A | 1.4 | 0.90 | 3.6 | 2.3 |
| 5 A | 2.8 | 1.8 | 7.2 | 4.7 |
| 10 A | 7.2 | 4.7 | 19 | 12 |
| 20 A | 19 | 12 | 49 | 32 |

For 2 oz, halve the width. Inner layers are often ½ oz: then double it.

- **IPC-2152** shows inner traces do about as well as outer ones, and that a nearby plane helps greatly. In a published 5 A, 10 °C example the required cross-section was ~390 mil² by IPC-2221, ~225 by IPC-2152, and ~86 with an adjacent plane. So IPC-2221 is **conservative** for inner layers near planes.
- Practical rule: **1 mm per amp** (1 oz), 0.7 mm per amp (2 oz) (ROHM). TI AN-1149 uses ≥15 mil (0.38 mm) per amp as a minimum.
- **Voltage drop usually decides first.** 5 A in a 2.8 mm × 50 mm trace: 18 squares × 0.5 mΩ = 9 mΩ, 45 mV, 0.22 W.

## 8. Vias for current

| Hole | Allowed current, 10 °C rise (TI SLVA959B) |
|---|---|
| 6 mil (0.15 mm) | 0.2 A |
| 8 mil (0.2 mm) | 0.55 A |
| 10 mil (0.25 mm) | 0.81 A |
| 12 mil (0.3 mm) | 0.84 A |
| 16 mil (0.4 mm) | 1.1 A |

- Plan for 0.5 A per 0.3 mm via, so that there is margin for uneven sharing.
- Vias nearest the source carry most current. Arrange them **across** the current flow in a wide row, not in a long line along it.
- Many small vias beat a few large ones, provided the anti-pads do not perforate the plane.
- Through-hole component pins also join layers: solder fills them.

## 9. Very high current

| Method | Range |
|---|---|
| Pours on several layers, stitched | To ~30 A |
| 2-4 oz copper | 20-60 A |
| Open mask with extra solder | +20-50%; inconsistent |
| Heavy copper (≥4 oz), inlaid copper coins | 50-200 A |
| Soldered or bolted busbars | 50 A and more |

- Thick copper needs wider spacing: ≥0.15-0.2 mm for 2 oz (JLCPCB 0.16/0.15 mm, PCBWay 7/8 mil), more beyond.
- Bolted terminals: large pads on both sides, a dense via ring, spring washers. The connection, not the trace, is usually the hot spot.
- Make the current enter and leave a pour across its **full width**. Corners concentrate the current.
- Above ~100 kHz, use wide opposing layers. Thickness does not help.
- Use a thermal camera on the prototype at full load.

## 10. Thermal relief

- **Through-hole pins in planes**: relief with four spokes, otherwise the solder does not flow. For high current: 4 wide spokes, or solid on one or two layers only.
- **Small SMD (0402, 0603)**: symmetrical connections on both pads. One pad on a big pour and the other on a thin trace causes **tombstoning**.
- **Power SMD, thermal pads, RF grounds**: solid.

## 11. LEDs and metal-core boards

- **Aluminium-core PCB**: one copper layer, thin thermally conductive dielectric (1-3 W/m·K; FR-4 is ~0.3), aluminium base. Suits power LEDs. No plated through-holes, one-sided routing.
- Dielectric withstand voltage matters if the base is earthed.
- Capacitance to the base is high, so switching nodes couple into it.
- An FR-4 board with filled vias to a heatsink is an alternative up to ~1-3 W per LED.

## 12. Checklist

- [ ] Power listed for each part; total compared with the board area
- [ ] Junction temperature estimated at maximum ambient, inside the enclosure
- [ ] Via array under each thermal pad, solid connections
- [ ] Bottom copper beneath hot parts unbroken
- [ ] Windowed stencil
- [ ] Trace and via currents checked at maximum, including necks near pins
- [ ] Voltage drop calculated for supply and return
- [ ] Heat-sensitive parts at a distance
- [ ] Reliefs correct for hand-soldered parts
