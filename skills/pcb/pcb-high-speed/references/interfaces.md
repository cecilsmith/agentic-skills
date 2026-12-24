# Interface Cookbook

> **Summary**
>
> Lookup page. Find your interface, copy the numbers into your design rules, then **confirm against your chip's own layout guide**, which takes priority. General technique is in `references/signal-integrity.md`; memory is in `references/ddr.md`.

> **Where the numbers come from**
>
> Mainly TI SPRAAR7J, SNLA387, SNLA426, SLLA270 and the Toradex Layout Design Guide. These are *vendor recommendations* and are often stricter than the standard. Where two disagree, both are given.

## 1. Master table

| Interface | $Z$ | Intra-pair skew | Inter-pair / group | Max length on board | Vias |
|---|---|---|---|---|---|
| USB 2.0 HS | 90 Ω diff ±10% | ≤1.1-1.3 mm | - | 200-300 mm | ≤4 (TI) |
| USB 3.x (5G) | 90 Ω diff | ≤0.13 mm | Not needed | 90-200 mm | ≤2 |
| PCIe | 85 Ω (add-in cards); 85-100 Ω by chip | ≤0.13 mm | Loose (inches) | 100-300 mm by chip and generation | 0-2 |
| SATA | 100 Ω (TI), 90 Ω (Toradex) | ≤0.13 mm | Not needed | 150 mm | ≤2 |
| HDMI (TMDS) | 100 Ω diff | ≤0.13 mm (TI); <5 ps | <150 ps | 250 mm | ≤2 |
| MIPI CSI/DSI D-PHY | 100 Ω (TI), 90 Ω (Toradex) | ~1 ps | 10 ps (Toradex), 40 ps (TI) | 200-250 mm | Few |
| LVDS | 100 Ω diff | <1 ps | <3.5 ps clock-data | - | Few |
| 1000BASE-T MDI | 100 Ω diff ±10% | ≤20 mil | ≤330 ps | 50-100 mm | ≤2 |
| 10/100 MDI | 100 Ω diff ±10% | ≤50 mil | - | 50-100 mm | ≤2 |
| RGMII / RMII | 50 Ω | - | ~50 ps to the clock | 150 mm | - |
| SGMII | 95-100 Ω diff | ≤0.13 mm | - | 190 mm | ≤2 |
| SD (52 MHz / SDR104) | 50 Ω | - | <100 ps / <20 ps | 100 mm | - |
| SPI, QSPI | 50 Ω if long | - | To the clock | Depends on edge | - |
| I²C | Uncontrolled | - | - | Set by capacitance | Any |
| CAN | 120 Ω diff (cable) | Loose | - | Stub ≤0.3 m | Any |

Conversion: outer layer ~6 ps/mm, inner ~7 ps/mm.

## 2. USB 2.0

- 90 Ω differential. Keep the pair short, over solid ground.
- **D+ and D− cannot be swapped.**
- Order from the connector: ESD array → (optional common-mode choke) → (optional series resistors, near the MCU) → controller.
- ESD array flow-through, <1-2 pF, within a few millimetres of the connector.
- Avoid a branch to a test point or second connector.
- **USB-C with USB 2.0 only**: A6/B6 are both D+, A7/B7 both D−. Join each pair with a very short link right at the connector. One crossover is unavoidable; keep it on the bottom layer, a few millimetres long.
- Full-speed (12 Mbit/s) devices are tolerant, but give the pair the same treatment because it costs nothing.
- Leave VBUS decoupling within the USB limit: a device may present 1-10 µF at attach.

## 3. USB 3.x and USB-C

- SuperSpeed pairs: 90 Ω. Third-party guidance for USB4 is 85 Ω with tight tolerance; check your retimer or controller guide.
- AC-coupling capacitors (typically 100 nF, 0402/0201) on the **transmit** pairs.
- USB-C has two TX/RX sets for the two plug orientations. Route both to the multiplexer with equal care, and place the multiplexer near the connector.
- Polarity swap within a SuperSpeed pair is allowed.
- Keep USB 3 away from 2.4 GHz antennas and their cables: its spectrum covers that band.

**Other USB-C pins**
- **CC1/CC2**: each needs its own 5.1 kΩ pull-down on a sink. Do not share one resistor. A TI controller guide suggests ≥8 mil width when CC also carries VCONN power.
- **VBUS**: size for up to 3 A, or 5 A with power delivery, on all four VBUS pins; use pours and several vias. Pins next to CC and SBU carry 20 V and more in PD designs, so use short-to-VBUS protection.
- **Shield**: solid connection to chassis, or to ground through the arrangement in `references/grounding.md` in the `pcb` skill.
- Fine-pitch connectors: check that your fabricator can hold the mask web and slots.

## 4. PCI Express

- The spec tolerates 70-100 Ω; **85 Ω** is the value for add-in cards. TI processor guides specify 95 or 100 Ω for some chips. Follow the chip.
- REFCLK: 100 Ω differential (SNLA426), 100 MHz, low jitter. Treat as a clock.
- AC capacitors on TX: 100 nF (Gen 1-2) or 220 nF (Gen 3+; 176-265 nF allowed). Close to the transmitter or connector, symmetrical.
- Intra-pair ≤5 mil. Lane-to-lane matching is not required; keep within an inch or so for convenience.
- Pair spacing ≥4-5× reference height. Interleave ground.
- **Polarity inversion is allowed.** Lane reversal only if the controller supports it.
- Gen 3+: void beneath capacitor pads, ground vias near signal vias, short stubs. Gen 4-5: low-loss laminate, back-drilling, simulated structures.
- Edge fingers: hard gold, 20-30° bevel, **no plane under the fingers**, no solder mask between them.

## 5. SATA

- Like PCIe. 10 nF AC capacitors in all pairs. ≤150 mm on board. No polarity swap (Toradex).

## 6. HDMI and DisplayPort

- HDMI 1.4/2.0: 100 Ω. Four pairs including the clock. Intra-pair ≤5 mil, inter-pair within ~150 ps.
- Flow-through ESD array with ≤0.3-0.5 pF at the connector.
- DDC (I²C), CEC, HPD: slow. Route away from the TMDS pairs. DDC is 5 V.
- DisplayPort: 100 Ω (85-100 by chip), 100 nF AC capacitors on main lanes, AUX pair also 100 Ω.
- Follow the connector pin order so that no pair has to cross.

## 7. MIPI CSI and DSI

- 100 Ω differential (50 Ω each to ground). The lines also carry **single-ended** 1.2 V low-power signals, so prefer **loose coupling** with each trace near 50 Ω (TI).
- Match lanes to the clock lane: within 10 ps (Toradex) to 40 ps (TI).
- Camera and display flex cables: ground between pairs. See the `pcb-flex` skill.
- C-PHY uses three-wire lanes: route each trio symmetrically with equal lengths.

## 8. LVDS

- 100 Ω differential, 100 Ω termination **at the receiver pins**.
- Intra-pair <1 ps, clock-to-data <3.5 ps (Toradex, for display links).
- Tolerant of ground offsets of about ±1 V. Suitable for board-to-board links.

## 9. Ethernet

```text
  PHY ==(100 ohm pairs)== [TVS] == [magnetics] ==(100 ohm)== RJ45
       digital GND                     |   void / no GND     | chassis GND
```

**PHY to magnetics (MDI)**
- 100 Ω ±10%, <2 inches (50 mm) preferred (SNLA387); Toradex accepts <100 mm.
- Matching 20 mil for gigabit, 50 mil for 10/100. ≤2 vias.
- Pairs ≥30 mil apart. Same-layer ground ≥3W (5W preferred) from the pair.
- TVS on the **PHY side** of the magnetics.
- Void two layers under parts sitting on the pair, with ~20 mil margin (all layers for automotive).

**Magnetics**
- Discrete: **no copper on any layer** beneath the transformer. It bridges the isolation and couples noise.
- RJ45 with integrated magnetics: ground beneath is allowed.
- Between transformer and RJ45: no digital ground. Keep chassis/earth copper ≥20 mil (0.5 mm) from digital ground (Toradex: 2 mm at the magnetics), joined by a high-voltage capacitor and ≥1 MΩ.

**Bob Smith termination** (general practice; not confirmed in a source document): 75 Ω from each cable-side centre tap to a common node, then 1 nF / 2 kV to chassis. Omit or change for PoE, as the PoE controller guide directs. Keep this node ≥2 mm from other copper.

**PHY side to MAC**
- MII/RMII/RGMII: 50 Ω, <6 inches. Series resistors at each driver.
- **RGMII needs a ~2 ns clock-to-data delay.** Most PHYs and MACs add it internally. Confirm in software settings, and do not add it in copper unless you must (~300 mm of trace).
- Bias resistor (RBIAS) right at the PHY pin, no noise nearby.
- 25/50 MHz crystal or clock kept away from the MDI pairs and RJ45.

## 10. SD, eMMC and SDIO

- 50 Ω, ≤100 mm. Skew to clock <100 ps at 52 MHz, <20 ps for SDR104/HS200.
- Series resistor (22-33 Ω) in CLK at the host.
- ESD parts at the card socket: ≤1-2 pF for UHS modes.
- Bulk capacitor (10 µF+) at the socket for hot insertion.
- CMD and DAT pull-ups 10-100 kΩ, position not critical.
- eMMC HS400: also match the data strobe.

## 11. SPI and QSPI

- Clock: series 22-47 Ω at the master, shortest route, spaced away from the others.
- Several slaves: daisy-chain with short stubs. Avoid a star.
- At >50 MHz, account for round-trip delay: clock out + device delay + MISO back.
- QSPI flash that boots the MCU: place within ~20-30 mm, on the same layer, over ground.
- Chip-select pull-ups at each device.

## 12. I2C

- Limited by bus capacitance: 400 pF for standard and fast mode. Trace is ~1 pF/cm on typical stackups (more over thin dielectrics), plus ~5-10 pF per device. Toradex recommends staying under ~100 pF at 400 kHz.
- Topology does not matter. Pull-ups may be anywhere, often near the master.
- $R_{pullup,max} = t_r/(0.85\,C_{bus})$. For 300 ns and 100 pF, 3.5 kΩ.
- SDA and SCL couple into one another over long parallel runs. Put ground between them for cables.
- Not for use between boxes without buffers.

## 13. UART, JTAG and SWD

- UART: uncritical. If it leaves the board, add ESD protection and series resistors.
- JTAG/SWD: series 22-33 Ω on TCK/SWCLK if cables are long, ground pin beside the clock, connector within ~50 mm of the MCU.
- JTAG chain: buffer TCK and TMS when driving more than 3-4 devices.
- **Always bring out the debug and serial ports**, even if only as test pads.

## 14. CAN

- Bus is 120 Ω with a terminator at **both ends only**. Provide a selectable terminator (jumper or switch) unless you know the board's position.
- **Split termination**: 2 × 60 Ω with 4.7-100 nF from the centre to ground. Improves emissions.
- From the connector: TVS → common-mode choke → terminator → transceiver.
- Route CANH/CANL as a pair. Exact impedance on a few centimetres of board does not matter at ≤1 Mbit/s. For **CAN FD** at 5-8 Mbit/s keep it short and near 100-120 Ω.
- Stub ≤0.3 m, trunk ≤40 m at 1 Mbit/s (SLLA270).
- 100 nF at the transceiver's VCC pin.

## 15. RS-485

- Protection next to the connector; layout with short, wide returns.
- 100-220 nF at VCC of the transceiver.
- Series pulse-proof resistors (5-10 Ω) between TVS and transceiver, if the TVS clamps above the transceiver's rating.
- 120 Ω at both ends of the trunk. Fail-safe biasing at one place only.
- Isolated types: separate bus-side ground plane, no overlap. See the `pcb-high-voltage` skill.
- Daisy-chain topology: use two parallel connectors so the trunk passes *through* the board and leaves no stub.

## 16. Parallel RGB, I2S and others

| Interface | Notes |
|---|---|
| Parallel RGB display | 50 Ω, series 22-47 Ω at the source, <100 ps skew to pixel clock. A strong EMI source: slow the edges |
| Camera DVP | As above, keep PCLK away from the sensor's analog supply |
| I²S / TDM | Series resistor on MCLK and BCLK; keep MCLK away from the codec's analog side |
| 1-Wire, buttons | ESD part and RC filter at the connector |
| PDM microphones | Series resistor on clock; route clock away from analog |
| JESD204 | Treat as PCIe Gen 3/4: 100 Ω, low-loss laminate, SYSREF matched to its device clock |
