# Physics of Layout

> **Summary**
>
> - Every current flows in a **loop**. You route the signal; the return path routes itself. Most layout failures are return-path failures.
> - Below roughly 10-100 kHz, return current takes the path of least **resistance** (it spreads out). Above that, it takes the path of least **inductance** (it hugs the underside of the trace).
> - Inductance is set by **loop area**. Nearly every rule in this set is a way to shrink a loop, or to keep one loop away from another.
> - What makes a net "high speed" is its **edge rate**, not its clock frequency.
> - A trace becomes a transmission line when its delay exceeds about 1/6 of the edge time.

## 1. Three questions that replace most rules

Ask these about every net that matters:

1. **Where does the current go, and how does it get back?** Trace the full loop with your finger, including vias, planes and capacitors.
2. **How fast does it change?** ($di/dt$ and $dv/dt$, which come from edge time.)
3. **What shares its path or sits next to it?** (Common impedance, magnetic coupling, electric coupling.)

Rules of thumb conflict with one another. These questions tell you which rule applies.

| Net type | Main hazard | What to minimise |
|---|---|---|
| High $di/dt$ (switcher input loop, gate drive, decoupling) | Magnetic field, inductive spikes | **Loop area** |
| High $dv/dt$ (switch node, clocks) | Electric-field coupling | **Copper area**, and distance to victims |
| High impedance (feedback node, op-amp input, crystal) | Picks up everything | **Node length and area** |
| High DC current | $IR$ drop, heat | **Resistance** (squares) |
| Fast edges over distance | Reflections, loss, skew | **Impedance changes** |

## 2. Current flows in loops

When a driver switches a line high, current leaves its supply pin, travels along the trace, and returns to the driver's supply through the reference plane and the decoupling capacitor. If any part of that loop is long or broken, the loop area grows, and so do inductance, noise and radiation.

```text
 GOOD: solid plane under the trace        BAD: trace crosses a slot
 driver ======trace======> load           driver ======trace======> load
        <-----return------                       <--+    slot    +---
 (return directly underneath)                       |____________|
                                          (return detours around the slot)
```

> **The most common serious mistake**
>
> Routing a fast signal across a gap in its reference plane. The gap may be a split, a row of overlapping via anti-pads, a slot, or the edge of a pour. The gap does not just raise trace impedance. It forces the return current around the gap and creates an antenna.

## 3. Where the return current goes

For a trace at height $h$ over a solid plane, the high-frequency return current density at horizontal distance $D$ from the trace centre is (TI SLYT499):

$$
\boxed{\, i(D) = \frac{I_0}{\pi h}\cdot\frac{1}{1+(D/h)^2} \,}
$$

Integrating gives the fraction of return current inside $\pm nh$:

| Within | Fraction of return current |
|---|---|
| $\pm 1h$ | 50% |
| $\pm 2h$ | 70% |
| $\pm 3h$ | 80% |
| $\pm 5h$ | 87% |
| $\pm 10h$ | 94% |

Three consequences:

- **Thin dielectrics are powerful.** With $h = 0.1$ mm, 87% of the return stays within 0.5 mm of the trace. With $h = 1.5$ mm (a two-layer board), it spreads over 15 mm.
- **You rarely need to split a ground plane.** At high frequency, digital return current already stays under digital traces. Keep digital traces out of the analog area and the currents separate themselves. See `references/grounding.md`.
- **Slow and DC currents are different.** They spread across the whole plane by resistance. Low-frequency, high-current returns (motors, audio power stages, heaters) *can* contaminate a precision circuit through a solid plane, so placement must keep that current path away from it.

> **Changing layers**
>
> When a signal moves through a via to a layer with a *different* reference plane, its return current must also change planes. Give it a path right there:
> - both planes are ground: add a **ground stitching via** next to the signal via;
> - one is ground and one is power: add a **stitching capacitor** (10-100 nF) between them nearby. This is worse than a via, so avoid it for fast nets.

## 4. Resistance

Count **squares**: a trace's length divided by its width. Resistance is squares × sheet resistance.

| Copper | Thickness | Sheet resistance at 25 °C |
|---|---|---|
| ½ oz | 17.5 µm | ~1.0 mΩ/square |
| 1 oz | 35 µm | ~0.5 mΩ/square |
| 2 oz | 70 µm | ~0.25 mΩ/square |

Copper gains about 0.39% resistance per °C, so a 100 °C trace is roughly 30% more resistive than at 25 °C.

**Example.** A 50 mm × 1 mm trace in 1 oz copper is 50 squares, so 25 mΩ. At 2 A it drops 50 mV and burns 0.1 W.

At high frequency, current crowds into the surface (**skin effect**). Skin depth in copper is about 66 µm at 1 MHz, 6.6 µm at 100 MHz and 2.1 µm at 1 GHz. Above ~10 MHz, thicker copper does not lower AC resistance. Wider copper does.

## 5. Inductance

$$
V = L\frac{di}{dt}
$$

| Structure | Typical inductance |
|---|---|
| Trace, no nearby plane | ~1 nH/mm (order of magnitude) |
| 50 Ω microstrip | ~0.3 nH/mm (7.5 nH/inch) |
| Through via, 1.6 mm board | ~1.2-1.4 nH |
| Mounted 0402 capacitor (pads + vias) | ~1-3 nH, depending on fanout |
| Plane pair, 0.1 mm apart | ~0.13 nH **per square** |
| Plane pair, 0.05 mm apart | ~0.065 nH per square |

**Example.** A 5 A switch current that changes in 5 ns through 5 nH makes a 5 V spike. Cut the loop to 1 nH and the spike is 1 V. No component change is as effective.

Ways to reduce inductance, best first:
1. Put the return **directly under or over** the forward path, with a thin dielectric. Opposing currents cancel each other's fields.
2. Shorten the path.
3. Widen the path. This helps only logarithmically for a lone trace.
4. Use several vias in parallel, alternating forward and return.

## 6. Capacitance

- Parallel plates: $C = \varepsilon_0\varepsilon_r A/d$. In FR-4, plates 0.1 mm apart give ~37 pF/cm²; 0.2 mm gives ~19 pF/cm².
- A signal via adds roughly 0.3-1 pF, depending on pad and anti-pad size.
- Capacitance **hurts** at op-amp inverting inputs, crystal pins, feedback nodes and gigabit pads. Remove copper beneath these where the dielectric is thin.
- Capacitance **helps** between closely spaced power and ground planes.

Coupled noise current is $i = C\,dv/dt$. A 1 pF overlap to a node slewing at 10 V/ns injects 10 mA. That is why switch nodes must stay away from feedback traces.

## 7. Edge rate and bandwidth

The spectrum of a digital edge extends to approximately

$$
\boxed{\, f_{\text{knee}} \approx \frac{0.35\ \text{to}\ 0.5}{t_{\text{rise}}} \,}
$$

A 1 MHz SPI clock driven by a modern MCU with 1 ns edges contains energy to 350-500 MHz. Therefore:

- Choose the **lowest drive strength / slew setting** that meets timing. It is the cheapest EMI fix available.
- Reserve **series resistor** footprints (22-47 Ω) at the source of clocks and fast buses.
- Do not call a net "low speed" because its data rate is low. Check the driver's edge time.

## 8. When a trace becomes a transmission line

Signals travel at $v = c/\sqrt{\varepsilon_{\text{eff}}}$:

| Structure on FR-4 | Delay |
|---|---|
| Microstrip (outer layer) | ~5.7-6.1 ps/mm (~150 ps/inch) |
| Stripline (inner layer) | ~6.8-6.9 ps/mm (~175 ps/inch) |

Treat a trace as a transmission line when its one-way delay is more than about 1/6 of the rise time:

| Rise time | Critical length |
|---|---|
| 5 ns | ~125 mm |
| 2 ns | ~50 mm |
| 1 ns | ~25 mm |
| 0.5 ns | ~12 mm |
| 0.1 ns | ~2.5 mm |

Beyond that length, control the **impedance** and **terminate**:

| Termination | How | Use for |
|---|---|---|
| Series (source) | $R_s = Z_0 - R_{\text{driver}}$ at the driver | Point-to-point CMOS, clocks, SPI. Default choice. |
| Parallel (end) | $R = Z_0$ to GND or $V_{TT}$ at the far end | Multi-drop buses, DDR address |
| Differential | $R = Z_{\text{diff}}$ across the pair at the receiver | LVDS, CAN, RS-485 |
| AC | $R + C$ to GND at the far end | Clocks where DC power matters |

The reflection coefficient at an impedance step is

$$
\Gamma = \frac{Z_2 - Z_1}{Z_2 + Z_1}
$$

A 10% impedance error reflects about 5%, which is why ±10% impedance tolerance is acceptable for most buses.

## 9. Crosstalk

A useful estimate for the coupling between two parallel traces over a plane, with centre spacing $D$ and height $h$:

$$
\text{Crosstalk} \lesssim \frac{1}{1+(D/h)^2}
$$

| Spacing $D/h$ | Upper-bound coupling |
|---|---|
| 1 | 50% |
| 2 | 20% |
| 3 | 10% |
| 4 | 6% |
| 5 | 4% |

- What matters is spacing relative to **height above the plane**, not trace width. The "3W rule" works only because width and height are usually similar in 50 Ω designs. Intel advises staying at least 3h apart.
- Crosstalk grows with **parallel length**, then saturates once the coupled delay exceeds half the rise time.
- In **microstrip** there is both near-end and far-end crosstalk. In ideal **stripline**, far-end crosstalk cancels. Near-end crosstalk remains in both. TI's SCAA082A calls stripline crosstalk "zero"; treat that as an overstatement.
- **Guard traces** are rarely worth it in digital layouts. Spacing or a thinner dielectric does more. A guard trace that is not stitched to ground often can resonate and make things worse. (High-impedance analog guards are a different technique; see the `pcb-analog` skill.)

## 10. How boards radiate

- **Differential-mode**: current around a loop. Field at distance $r$ is $E = 263\times10^{-16}\,f^2 A I / r$ (SI units; TI AN-2155). It grows with loop area and with the *square* of frequency. Shrink loops.
- **Common-mode**: noise voltage between the board's ground and an attached cable drives the cable as an antenna. A few microamps of common-mode current on a cable is enough to fail an emissions test. This is the usual cause of failure.

So: keep fast circuits away from connectors, keep the ground plane solid between connectors, and filter at the connector. See the `pcb-emc` skill.

## 11. Cheat sheet

| Quantity | Number |
|---|---|
| 1 oz copper | 35 µm, 0.5 mΩ/square |
| Delay | 6 ps/mm microstrip, 7 ps/mm stripline |
| Bandwidth | $0.35/t_r$ to $0.5/t_r$ |
| Critical length | 25 mm per ns of rise time |
| Via | ~1.3 nH, ~1 mΩ, ~0.5 pF |
| Return current | 80% within $\pm3h$ |
| Crosstalk | ≤10% at 3h, ≤4% at 5h |
| Unit conversion | 1 mil = 0.0254 mm; 40 mil ≈ 1 mm |
