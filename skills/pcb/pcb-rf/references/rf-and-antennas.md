# RF and Antennas

> **Summary**
>
> - For a first product, use a **certified module** and follow its antenna keep-out precisely.
> - Copy the chip vendor's reference design exactly: stackup, parts, positions, vias.
> - 50 Ω from chip to antenna, short, straight, no layer changes, solid ground below, stitching vias alongside.
> - Antenna at the **board edge or corner**, no copper on *any* layer in its keep-out, tuned in the **final enclosure**.
> - Always include a **pi matching network** at the antenna.

## 1. Choose the approach

| Approach | Skill | Certification |
|---|---|---|
| Certified module with antenna | Low | Usually reuses the module's radio approval |
| Module with external antenna connector | Low-medium | Only with approved antennas |
| Chip plus reference design | High | Full testing |
| Custom RF | Specialist | Full testing |

## 2. Stackup

- **Four layers** strongly recommended (Infineon AN91445, Espressif): L1 RF and parts, **L2 uninterrupted ground**, L3 power, L4 the rest.
- L1-L2 distance as in the reference design. TI SWRA640 warns that matching values depend on this height.
- Two layers can work at 2.4 GHz only if the whole bottom beneath the RF section is ground. Use CPWG to keep the width practical.
- FR-4 is suitable to ~3 GHz for anything, and to ~6 GHz for short runs.

## 3. The 50 ohm line

- Microstrip or CPWG. For CPWG keep the side gap **smaller than the dielectric height** to be truly coplanar.
- Infineon's CPWG feed widths for two-layer FR-4 ($\varepsilon_r$ 4.3): 1.65 mm on 1.5 mm, 1.3 mm on 1.0 mm, 0.84 mm on 0.5 mm. (These assume a particular gap; use a calculator for yours.)
- Match trace width to component pad width if possible (~0.5 mm for 0402). Fewer steps, fewer reflections.
- **Length**: as short as possible. Under ~3 mm at 2.4 GHz, width hardly matters.
- **No vias** in the RF path. Curves with radius ≥3W, or mitred 45° corners.
- No stubs. Shunt parts sit **on** the line, with their pad overlapping it.
- Solder mask over the line is acceptable below ~6 GHz. Remove it above ~10 GHz.
- No other signals beneath or beside. Keep digital traces ≥3-5 mm away.

```text
   GND pour  o   o   o   o   o   o      o = stitching vias, <= lambda/20
   ------------ gap --------------
   =========== 50 ohm trace =====[L]==+===== antenna
   ------------ gap ---------------  [C]
   GND pour  o   o   o   o   o   o    o  <- own ground via at the pad
```

## 4. Stitching vias

- Spacing ≤λ/20 along both sides of a CPWG:

| Frequency | λ/20 on FR-4 (outer layer) |
|---|---|
| 868/915 MHz | ~9 mm |
| 2.45 GHz | ~3.4 mm |
| 5.8 GHz | ~1.4 mm |

- Every shunt component gets its **own ground via**, or two, next to its pad. Never share.
- Stitch the ground pour at its edges and around the antenna boundary.

## 5. The transceiver area

1. Exposed pad: solid ground, many vias (Espressif: ≥9 for ESP32-S3).
2. **Decoupling per supply pin**, smallest value nearest, each with its own via (SWRA640). Order the supply trace as: bulk → small capacitor → pin.
3. **Balun and matching parts** placed exactly as in the reference design. Differential RF outputs must be symmetrical to the balun.
4. **Crystal** near the chip but away from RF: Espressif specifies ≥2.0 mm from the clock pin with ground isolation. Load capacitors symmetrical, in a tight loop.
5. On-chip DC/DC inductor and capacitor: tight. TI warns poor layout can cost over 5 dB of sensitivity.
6. Main supply trace wide (≥25 mil for ESP32-S3), star-fed to the RF supply pins.
7. Flash and other digital buses leave on the side opposite the antenna, with series resistors.

## 6. Matching networks

- Place a **pi network** (shunt-series-shunt) at the antenna feed. If the chip needs its own match, place a second one there.
- Initially populate with 0 Ω in series, shunts empty. Then tune with measurements.
- High-Q parts: C0G capacitors, wire-wound or multilayer RF inductors. 0402 or 0201.
- Space inductors apart, or turn neighbours 90° to one another.
- Tight tolerance on small values: ±0.1 pF.

## 7. Antenna types

| Type | Size at 2.4 GHz | Good | Bad |
|---|---|---|---|
| PCB meander (MIFA) | ~7.2 × 11.1 mm (Infineon) | Free | Detunes, needs area |
| PCB inverted-F (IFA) | ~4 × 20.5 mm (Infineon) | Free, wide bandwidth (~220 MHz) | Longer |
| Ceramic chip | ~3 × 1.5 mm + clearance | Small | Narrower band, cost, relies on board ground |
| External (U.FL/SMA) | Off-board | Best performance | Cost, assembly |
| Patch | ~λ/2 | Directional, GNSS | Large |

- **The board ground is half of the antenna** for monopoles, IFAs and chip antennas. A quarter wavelength of ground (~30 mm at 2.4 GHz, ~80 mm at 900 MHz) along the relevant direction is desirable. Small boards at sub-GHz have poor efficiency, whatever the antenna.
- Copy a published antenna **exactly**, including board thickness. Infineon tabulates different end lengths for each board thickness.

## 8. Antenna placement

```text
      <- keep-out: no copper on ALL layers ->
   +--------------------------------------+
   |   [ANTENNA]  at the board edge       |
   |                                      |
   +======== ground edge, stitched =======+
   |  matching   |                        |
   |  RF chip    |   rest of the circuit  |
```

- At a **corner or edge**, element pointing outward.
- Keep-out clear of copper, traces, parts, screws, batteries **on every layer and in the product around it**.
- Chip-antenna ground clearance ≥0.8 mm as a minimum, 2-3 mm better (Infineon), or as its datasheet states.
- Espressif: ≥15 mm clearance around the antenna within the enclosure.
- No metal enclosure, metallised paint, LCD, or battery near it. Hands and bodies detune it as well.
- Plastic nearby lowers resonance: **tune in the enclosure**.
- Two antennas: as far apart as possible (≥λ/4), at right angles.
- Do not place it beside USB 3, HDMI, DDR or switching regulators.

## 9. Modules

- Module antenna **overhanging the board edge**, or over a cut-out. Second best: at the edge with the keep-out of the datasheet cleared on all layers, extending sideways as shown.
- Never in the middle of the board with ground beneath the antenna.
- Solid ground beneath the shielded part of the module. No signals on the top layer beneath it.
- 10 µF + 100 nF at the supply pin. Wi-Fi transmit bursts reach 300-500 mA, so keep the supply path wide.

## 10. GNSS and other receivers

- GNSS signals are ~−130 dBm. Any noise at 1575 MHz blinds the receiver.
- Antenna facing the sky, patch centred on a ground plane of the size the datasheet requests (often 50-70 mm square).
- LNA and SAW filter **at the antenna**, before any long trace.
- Keep all clocks, DC/DC converters, displays and USB 3 far away.
- Active antenna: feed bias through an inductor (~27-100 nH) with a series current limiter and ESD part with very low capacitance.

## 11. Coexistence and desense

"Desense" is loss of receiver sensitivity from your own board's noise.

- Look for clock harmonics in band. The 24th harmonic of a 100 MHz clock is at 2.4 GHz.
- Slow the edges, spread the spectrum (not for USB or RF clocks), shield, or move the source.
- Bluetooth and Wi-Fi on the same chip share one antenna in time. Separate radios need spacing or filters.
- Test: measure packet error against signal level with each subsystem on and off.

## 12. Power amplifiers and LNAs

- **PA**: large supply currents, and heat. Solid thermal via array, bulk capacitance at the drain feed, bias inductor/quarter-wave line as given. Harmonic filter immediately after. Isolate input from output by distance or a shield wall, or it oscillates.
- **LNA**: as close as possible to the antenna. Every 0.1 dB of loss before it adds 0.1 dB of noise figure. Source-lead via inductance is part of the design; copy it.
- **Mixers/PLLs**: loop-filter parts close to the chip, compact, away from digital. VCO supply through its own LDO. Reference clock treated as sensitive.

## 13. Shielding

- Lay out a shield-can footprint with an open-mask ground track and vias every few mm.
- Compartments: separate the PA, receiver, and digital sections.
- A can has resonances. For a cavity of largest dimension $a$, the lowest is roughly $f\approx c/(\sqrt2 a)$ for a square one: 30 mm → ~7 GHz.
- Signals enter the can on inner layers, or through filters.

## 14. Microwave and mmWave

Above ~10 GHz (Rogers, and TI SPRACG5 for 77 GHz radar):

- Use RF laminates with stable $\varepsilon_r$ and low $D_f$: RO3003 (5 mil) or RO4835 LoPro (4 mil) for the top dielectric. **Hybrid stackup**: RF laminate on top, FR-4 for the rest.
- **Thin dielectric**, so the wave stays in the dielectric and vias remain short. On thin dielectrics, conductor loss dominates, so use **smooth copper** (rolled is best).
- **Finish**: avoid ENIG in RF paths; TI uses immersion silver.
- **No solder mask** over RF lines and antennas.
- CPWG with microvias close to the edges, positions precise.
- The chip's BGA-to-line transition is a designed structure. Copy it exactly from the vendor for the same laminate.
- Plating thickness and etching tolerance change impedance and phase. Ask for laser direct imaging and measured dimensions.
- Include test coupons (through lines, resonators) on the panel.
- Everything is simulated electromagnetically in 3D.

## 15. Test and tuning

1. Include a U.FL or a coax switch connector, or 0 Ω selection between the antenna and connector.
2. Calibrate the network analyser to the end of a short coax pigtail soldered at the feed, with ferrites on the cable.
3. Tune inside the final enclosure, with battery, screen and cables in place.
4. Target return loss better than 10 dB across the band. VSWR 2:1.
5. Good match is not efficiency: a 50 Ω resistor is matched as well. Compare range or total radiated power.

## 16. Checklist

- [ ] Reference design followed for stackup, parts and positions
- [ ] 50 Ω calculated for the real stackup, one layer, no vias
- [ ] L2 solid under the RF section
- [ ] Stitching ≤λ/20, one via per shunt part
- [ ] Pi network at the antenna
- [ ] Antenna keep-out on all layers, *and* checked in the 3D enclosure model
- [ ] Crystal, DC/DC, USB 3 kept apart from the antenna
- [ ] Test connector
- [ ] Shield footprint
- [ ] Regulatory approach decided
