# High-Speed Digital

> **Summary**
>
> - **Continuous ground reference** from driver to receiver. This outranks every other rule.
> - Constant impedance; as few vias, stubs, connectors and parts as possible.
> - Match length **within** a pair tightly, at the place where the mismatch arises. Match **between** pairs only as much as the interface needs.
> - Space pairs ≥5× the height above the plane (or 5W) from each other, and more from clocks.
> - Above ~5 Gbit/s, vias, capacitor pads, connector pads and laminate loss become the design.

## 1. How careful do you need to be

| Tier | Examples | What is needed |
|---|---|---|
| 1. Slow | I²C, UART, SPI <10 MHz, GPIO | Ground plane. Series resistor on clocks |
| 2. Moderate | SPI 50 MHz, SDIO, RMII, USB 2.0, 100M Ethernet | Impedance roughly controlled, solid reference, modest matching |
| 3. Fast | Gigabit Ethernet, USB 3 (5G), PCIe Gen 1-2, HDMI, MIPI, DDR3/4 | Controlled impedance, strict matching, via care |
| 4. Very fast | PCIe Gen 3-5, USB4, 10G+ | Low-loss laminate, back-drilling, simulated pads and vias |

## 2. The reference plane

- Use **ground**, not power. TI does not recommend power-plane reference for high-speed pairs.
- No splits, voids or via slots beneath. Stay ≥1.5W from voids (SPRAAR7J); for PCIe Gen 5, ≥4× the reference height.
- Stay ≥5× the height from the plane edge; for multi-gigabit pairs SPRAAR7J asks ≥90 mil (2.3 mm).
- If crossing a split is truly unavoidable, place stitching capacitors (≤1 µF, often 10-100 nF) right at the crossing, one each side of the pair. This is damage limitation, not a solution.

## 3. Routing a differential pair

- Route both legs **together and symmetric**, on the same layer, with constant gap.
- Nothing between the legs: no vias, no parts, no other traces.
- Bends ≥135° interior angle (45° turns) or arcs. Balance left and right turns.
- Fan out from pins symmetrically. Keep the uncoupled part short: BGA breakout under ~0.25 inch (6 mm).
- **No stubs.** No test points or probe pads on the pair.
- Do not route under crystals, oscillators, switching regulators, magnetics, mounting holes, or near board edges.
- **Polarity swap**: allowed on some links (PCIe, USB 3 SuperSpeed) and not on others (USB 2.0 D+/D−, SATA per Toradex). Check first.
- Lane swaps: only if the controller supports them.

## 4. Length matching

Two different requirements that are often confused:

| Type | Why | Typical limit |
|---|---|---|
| **Intra-pair** (P vs N) | Skew becomes common mode: EMI and eye closure | 5 mil (0.13 mm) for 5+ Gbit/s; 1.1-1.3 mm for USB 2.0 |
| **Inter-pair** (lane to lane) | Clock-to-data timing or deskew range | Tight for DDR, MIPI and HDMI. Very loose for PCIe |

- **Compensate at the mismatch.** If a bend makes the outer leg longer, add the small bump right there, not at the far end. Toradex: within 15 mm.
- Compensate **each segment** (between vias, capacitors, connectors) separately, so the pair is in phase everywhere.
- Match in **time**, not only length: inner layers are ~15% slower than outer ones. TI's DDR guide divides microstrip length by 1.1 to compare with stripline. Include via length and package delays if the vendor publishes them.
- Do **not** over-match. Links with embedded clocks (PCIe, SATA, USB 3) tolerate inches between lanes. Extra serpentines only add loss and crosstalk.

## 5. Serpentines

```text
 small bump on one leg (intra-pair):      long meander (inter-pair / single-ended):
    ___/\__/\___                              __    __    __
    ____________                             |  |  |  |  |  |    gap S >= 3-5 x height
                                          ___|  |__|  |__|  |___
```

- Gap between parallel sections of a meander: ≥3× the dielectric height as a minimum; Toradex says 4W and TI's SPRAAR7J >5W. Tight meanders couple to themselves and arrive *early*.
- Segment length ≥1.5W; ≥3W between bumps.
- Keep amplitude small and spread the meander out.
- Prefer rotating the part or swapping pins, over meandering.

## 6. Vias

A via is a discontinuity, normally capacitive, and it may have a **stub**.

- Limit count: 0-2 per leg for multi-gigabit. Equal numbers on both legs, placed symmetrically.
- **Ground vias** symmetric beside every signal-via pair: within 200 mil (SPRAAR7J), within 50 mil for PCIe Gen 5 (SNLA426). Closer is better.
- **Stubs**: a signal leaving on L3 of a thick board leaves an unused barrel below. It resonates at $f = v/(4\,l_{stub})$, and does harm well below that frequency.

| Stub length | Quarter-wave resonance (FR-4) |
|---|---|
| 0.4 mm | ~94 GHz |
| 0.8 mm | ~47 GHz |
| 1.6 mm | ~23 GHz |
| 2.4 mm | ~16 GHz |

  Real vias resonate lower because of pad capacitance. TI's limit is stub <15 mil (0.38 mm), otherwise back-drill.
- To avoid stubs, go from the top layer to the **bottom or a low layer**.
- **Remove unused pads** on inner layers, and enlarge anti-pads (~30 mil), possibly merging the pair's two anti-pads into one oval.
- Stagger groups of vias so they do not cut the plane.

## 7. AC-coupling capacitors and other pads

- Small packages: 0402 or 0201. Identical positions on both legs. Never offset.
- Place where the interface specifies: PCIe near the transmitter (or connector); USB 3 on the transmit pairs.
- A pad is wider than the trace, so its impedance is low. **Void the reference plane beneath** the pads: TI recommends 100% of the pad area, two layers deep. For ESD devices and common-mode chokes, ~60%.
- Do not void more than needed. Check that the next layer down is ground.
- ESD parts: choose <0.5 pF (≤0.2-0.3 pF for 10G+), flow-through packages, on the trace without a stub.

## 8. Spacing

| Pair to... | Minimum |
|---|---|
| Another pair | 5W or 5h (30 mil in TI's example) |
| Other signals | 30 mil (0.75 mm) |
| Clocks, periodic signals | 50 mil (1.27 mm) |
| Copper pour on the same layer | ≥3h, unless computed as coplanar |
| Switching nodes, inductors | As far as possible, ≥10 mm |

Do not place TX and RX pairs of the same link tightly together. Near-end crosstalk from a strong transmitter into a weak received signal is the worst case.

## 9. Connectors

- **Through-hole** connector: approach on the **opposite side** (bottom) to avoid a stub through the board. **Surface-mount**: approach on the same side.
- Ground pins get their own via, close by.
- Void beneath wide connector pads for ≥5 Gbit/s.
- ESD part at the connector, then any choke, then the capacitor or IC.
- Board-to-board: interleave grounds; put pairs in ground-signal-signal-ground order.

## 10. Clocks

- Source-terminate (22-33 Ω) **at the driver**.
- Point-to-point only. For multiple loads use a clock buffer, or one series resistor per branch fanned out from the driver, with matched lengths. Never a long daisy chain or T-branch.
- Keep on inner layers where possible, or short on the outer layer, ≥3-5W from all else.
- Stay away from connectors and board edges.
- Oscillator modules: decouple with the bead and capacitor recommended, ground beneath, no other signals beneath.
- **Crystals** are high-impedance analog circuits. See `references/special-circuits.md` in the `pcb` skill.

## 11. Single-ended buses

- Consistent impedance (~50 Ω) and a solid reference.
- Series termination 22-47 Ω at the driver when longer than the critical length.
- For source-synchronous buses (RGMII, SDIO, QSPI, parallel RGB), match data to its clock as the timing budget requires. At 6.5 ps/mm, 100 ps equals ~15 mm, so be reasonable.
- Avoid stubs: daisy-chain through pads.
- **Simultaneous switching noise**: wide buses need good decoupling and a low-inductance ground at the driver. Use lower drive strength.

## 12. Loss budget

$$
\text{Total loss} = \text{length}\times\text{dB/inch} + \text{vias} + \text{connectors} + \text{packages}
$$

Evaluate at the Nyquist frequency (half the bit rate for NRZ). TI's PCIe example (SNLA426):

| | Gen 3 (8 GT/s) | Gen 4 (16 GT/s) | Gen 5 (32 GT/s) |
|---|---|---|---|
| Nyquist | 4 GHz | 8 GHz | 16 GHz |
| CPU package | 3.5 dB | 5 dB | 9 dB |
| System board | 13 dB | 14 dB | 16 dB |
| Connector | 0.5 dB | 0.5 dB | 1.5 dB |
| Add-in card | 6.5 dB | 8.5 dB | 9.5 dB |
| **Total** | **23.5 dB** | **28 dB** | **36 dB** |

If you exceed it: shorten, use lower-loss laminate (see `references/stackup.md` in the `pcb` skill), widen traces, or add a redriver/retimer. Allow ~10% extra loss for temperature and humidity on FR-4.

## 13. When to simulate

| Situation | Tool |
|---|---|
| Trace width for a target impedance | Fabricator calculator or 2D field solver |
| Termination choice, ringing | IBIS simulation |
| DDR above ~1600 MT/s | Vendor IBIS models plus timing analysis |
| Links ≥8 Gbit/s | S-parameters and IBIS-AMI |
| Vias, capacitor pads, connectors ≥10 Gbit/s | 3D electromagnetic solver |

## 14. Checklist

- [ ] Ground reference unbroken from pin to pin; checked by viewing trace and plane layers together
- [ ] Impedance calculated for the *actual* stackup
- [ ] Vias: count, symmetry, ground neighbours, stubs
- [ ] Intra-pair skew met in every segment
- [ ] Inter-pair matching appropriate, not excessive
- [ ] No stubs, no test pads on pairs
- [ ] AC capacitors symmetrical, plane voided beneath
- [ ] ESD parts in line and low capacitance
- [ ] Spacing to clocks, edges, regulators
- [ ] Polarity and lane swaps permitted by the controller
