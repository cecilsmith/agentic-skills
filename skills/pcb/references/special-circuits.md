# Special Cases

> **Summary**
>
> Circuits with their own rules. Each entry gives **why it is special**, then what to do.

## 1. Crystals

**Why special:** extremely high impedance, microwatt signals, picofarads matter. A 32.768 kHz crystal is the most sensitive.

$$
C_L = \frac{C_1C_2}{C_1+C_2} + C_{stray}, \qquad C_{stray}\approx 2\text{-}5\ \text{pF}
$$

From ST AN2867:
1. As close as possible to the pins, short symmetrical traces. Do not cross other nets.
2. **Load capacitors beside the crystal**, symmetrical, with their grounds joined and returned to the MCU's nearest VSS pin by a short path.
3. **Guard ring** of ground around the crystal, capacitors and traces.
4. **Ground beneath**. ST suggests a local ground island on the layer below, joined to ground near the MCU's ground pin. With a solid plane on L2, the plane does this. With a thin (0.1 mm) dielectric, consider clearing L2 beneath the pads and referencing L3, to reduce stray capacitance.
5. **No signals beneath or beside**, especially not switching nets on adjacent pins.
6. Do not ground a metal can to the oscillator's ground, unless the datasheet says so.
7. Series resistor footprint in OSC_OUT to limit drive level.
8. For 32 kHz: clean off flux; conformal coating if there is moisture. Leakage stops the oscillator.
9. No test points on the crystal nets. Measure at a clock output pin.
10. Keep away from board edges, heat and mechanical stress.

## 2. Current shunts and Kelvin connections

**Why special:** the shunt's milliohms are comparable to those of solder and copper.

```text
  GOOD: sense from the inside           BAD: sense from the current path
   ####[ pad ]--shunt--[ pad ]####       ####[ pad ]--shunt--[ pad ]####
           |            |                 |                           |
           +---pair-----+                 +----------- pair ----------+
```

- Take the sense lines from the **inner edges** of the pads, centred. Four-terminal shunts below ~1 mΩ.
- Route both as a tight pair, equal length, to the amplifier. No current flows in them, and no other net connects to them.
- Current must enter and leave the shunt straight and evenly across its width.
- Do **not** join multiple alternative footprints to the same sense net. ROHM measured 2.36 mΩ for a 2.00 mΩ shunt (18% error) for this reason, and 2.04 mΩ after correction.
- Parallel shunts: sum with equal resistors from each, not by joining sense points.
- **Net ties** keep the sense net separate in the CAD tool. Without them, the tool merges it with the power net and may connect it anywhere.
- Filter at the amplifier: matched series resistors (10-100 Ω) and a differential capacitor.
- Copper resistance has 0.39%/°C drift, so avoid using a trace as a shunt, except for crude overcurrent detection.

The same Kelvin idea applies to: remote voltage sensing, precision references, gate returns, load cells, and battery sensing.

## 3. Capacitive touch

**Why special:** you are *measuring* femtofarads-picofarads of stray capacitance.

| Item | Guidance |
|---|---|
| Button | Round or rounded square, 10-12 mm (TI) |
| Gap between buttons | ≥3 mm (Microchip), more with thick overlays |
| Slider/diamond electrodes | 3-5 mm, 0.5 mm gaps |
| Trace | As thin as the fabricator allows (0.1-0.2 mm), short, on the **opposite** layer |
| Ground on the same layer | ≥0.25-0.5 mm from the sensor |
| Ground behind | **Hatched**, 25-50% fill (Microchip), or none directly beneath |
| Overlay | Thin, high permittivity, glued with **no air gap** |

- Ground close by reduces noise and also sensitivity. A **driven shield** at the sensor's potential gives better results, especially with water.
- Do not run traces of different sensors in parallel for long, or beside communication lines. Cross at 90°.
- Series resistor (~470 Ω-10 kΩ, per vendor) at the controller pin.
- Keep LEDs, their traces, and switching supplies away. LED lines near sensors need a bypass capacitor, so their impedance does not change.
- No metal paint on the overlay.

## 4. Batteries, chargers and BMS

**Why special:** the source is always live, delivers huge fault currents, and is measured with millivolt precision.

- **High current path** (cell → fuse → FETs → shunt → terminal): short, wide, straight, on one side of the board. Quiet measurement electronics on the other.
- **Two grounds**: a low-current IC ground joined to the high-current path at **one point, at the shunt's cell side**, as the TI guides direct. ESD ground follows the high-current path.
- **Cell sense** lines: Kelvin from the cell tab, not from the power path. RC filter near the monitor. A **fuse or series resistor at the connector** for each: a shorted sense trace burns.
- Sense traces are at different potentials: spacing for the full stack voltage, ordered by potential.
- Balancing resistors get hot. Spread them out, away from the monitor IC and thermistors.
- Shunt: Kelvin pair to the gauge, filters at the IC.
- Protection FETs: copper on both drains and sources.
- Connect cells in the specified order: design for random connection, or use a connector that ensures the sequence.
- High-voltage packs: isolated communication (transformer, capacitor), creepage at full pack voltage, slots, and fusing at each board.
- **Charger ICs** are switching converters: see the `pcb-power` skill. The battery-temperature thermistor must touch the cell, not the board.
- No copper, vias or sharp parts where a pouch cell rests. Never place cells above hot parts.

## 5. LEDs

- **Addressable strips** (WS2812): 100 nF at each, 300-500 Ω in the data line near the first, supply fed from several points, ≥1000 µF at the input.
- **Matrix/multiplexed**: row currents are large and pulsed. Wide copper and local bulk capacitance.
- **PWM dimming** of long strings: treat as a switching loop. Slow the edges.
- **Power LEDs**: thermal design first. See the `pcb-thermal` skill.
- Optical: matt black or white solder mask; keep silkscreen away from light paths.

## 6. Relays, solenoids and contactors

- Flyback diode at the coil; for quicker release a Zener or TVS in addition.
- Coil current loop away from logic and resets.
- Contacts: slots and creepage between contact and coil. Traces sized for fault current.
- Snubber or MOV at the contacts or the load.

## 7. MEMS sensors

- **Accelerometers and gyros**: near the board's stiff point (mounting screw region but not touching stress), not in the centre of a vibrating span. Symmetrical copper and pads. No vias or traces under the package on the top layer. No thermal gradients.
- **Pressure and humidity**: vent opening, slot for thermal isolation, no coating or washing over the port.
- **Bottom-port microphone**: hole in the board as in the datasheet, ring-shaped ground pad fully soldered, no paste in the hole, no vias within the ring.
- **Magnetometers**: see the table in the `pcb-analog` skill.

## 8. Board-to-board and backplanes

- 30-40% ground pins, distributed. Fast nets each beside a ground.
- Hot-swap: longer ground and power pins, inrush limiter, pre-charge.
- Define which board terminates. Avoid stubs onto unplugged slots.
- Press-fit pins: hole tolerance ±0.05 mm, keep-out for the tool.
- Stacked boards: align the connectors of both boards in one combined CAD project. Tolerances add; do not place two rigid connectors far apart without float.
- Standoffs carry loads, not the connectors.

## 9. Two-layer boards done well

1. Bottom layer = ground. Treat every bottom trace as an exception.
2. Put the MCU in the centre, connectors around the edge.
3. Power as wide traces on top, tree-shaped, over ground.
4. Capacitors at every pin on the top, with direct ground vias.
5. Ground island under the MCU and crystal (SZZA009).
6. Fill, stitch, and check for isolated regions.
7. USB: short, coplanar ground on both sides.
8. Switching converter: input capacitor loop on top, unbroken ground beneath.
9. If you find more than ~15-20 bottom traces breaking the ground, change to four layers.

## 10. Single-sided and home-made boards

- Jumper wires for crossings; use 0 Ω 1206 resistors as bridges.
- ≥0.3-0.4 mm traces and gaps. Pads ≥1.8-2 mm for through-hole parts.
- Ground fill between traces, wide. Star the noisy returns.
- Mirror the artwork correctly: print text as a check.
- CNC milling: isolation width equals the tool's; no plated vias.

## 11. Automotive

- 12 V rail: reverse polarity, load dump (~35-40 V clamped, higher unclamped), cold crank (down to ~3-6 V), jump start 24 V.
- AEC-Q parts, soft-termination ceramics, two capacitors in series on the battery line.
- CISPR 25 emissions are far stricter than consumer limits: extra filter stages, shield footprints, spread spectrum.
- Automotive Ethernet (100/1000BASE-T1): single pair of 100 Ω, common-mode choke, void **all** layers beneath the coupling parts, tight symmetry.
- Thermal cycling −40 to 125 °C: high-$T_g$, small or leaded packages.

## 12. Harsh, wet and outdoor

- Conformal coating: keep-outs for connectors, test points, switches, and sensors. Plan it in the drawing.
- Increase spacing: pollution degree 3.
- Avoid DC bias between adjacent traces in humid areas (dendrites). Clean flux residue.
- Potting: stress on ceramic parts, changes RF tuning, blocks convection.
- Drain holes, vertical mounting, connectors facing down.
- Immersion silver corrodes in sulphurous air. Use ENIG, and anti-sulphur resistors.

## 13. High temperature

- Polyimide or high-$T_g$ (≥170-180 °C) laminate above ~125 °C.
- Solder with a higher melting point. Watch ceramic capacitance loss (X8R, C0G).
- Copper-FR-4 adhesion declines: larger pads.
- Copper resistance +39% at 100 °C above ambient. Resize the traces.

## 14. Vibration and shock

- More mounting points: push the first board resonance above the excitation.
- Heavy parts near mounts, bonded with adhesive, leads formed.
- Large BGAs and ceramics away from maximum curvature.
- Latching connectors and strain-relieved cables.
- Fillets or teardrops on all pads.

## 15. Space, vacuum and radiation

- No convection: conduction to the chassis via copper planes, wedge locks, and thermal straps.
- Low-outgassing materials (ASTM E595). No pure tin (whiskers).
- Corona at partial pressure: spacing or coating even at a few hundred volts.
- Radiation: tolerant parts, latch-up protection with a current limiter per rail.
- IPC class 3/A or ECSS rules.

## 16. Medical

- IEC 60601-1: patient and operator protection, 8 mm typical at mains, leakage current in µA.
- Limit capacitance across isolation. Y capacitors are strictly limited.
- Defibrillator-proof inputs: high-energy resistors, gas tubes, and spacing for kilovolts.
- Biopotential inputs: guard, driven right leg, symmetrical inputs.

## 17. Ultra-low power

- Leakage in the nA range matters: no solder mask defects, clean board, large pull-up values, C0G or low-leakage capacitors on always-on rails.
- Isolate debug connectors and LEDs from the sleeping circuit by jumpers.
- Provide a series link for a µA meter.
- High-value feedback dividers (MΩ) are noise-sensitive: tiny nodes, guard, or feed-forward capacitor.

## 18. Very small boards and wearables

- 0201 or 01005 only where the assembler supports it.
- 0.6-0.8 mm thickness; watch warping.
- Antennas suffer most: decide on the antenna first.
- Skin contact: ESD, sweat, nickel-free finish.
- Test pads double as pogo-pin charging or programming contacts.

## 19. Pulsed lasers, LiDAR and fast pulses

- Aim: tens of amps within 1-3 ns. Loop inductance <1 nH.
- GaN FET, capacitor and laser in a loop on the top layer with return directly beneath, as in the `pcb-power` skill.
- Many small C0G capacitors in parallel.
- Receiver (APD + TIA) shielded, on the opposite end, with its own supply filter.

## 20. High-density FPGA and processor boards

- Floorplan **pins with the layout**: assign FPGA I/O after placement.
- Respect bank voltages. Put one interface in one bank group.
- PDN by simulation or vendor spreadsheet, with core rail remote sensing.
- Transceiver banks face their connectors.
- Reserve time: escape, DDR, power, then the rest. See the `pcb-high-speed` skill and the `pcb-bga` skill.
