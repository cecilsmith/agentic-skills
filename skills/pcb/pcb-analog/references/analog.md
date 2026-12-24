# Analog and Mixed-Signal

> **Summary**
>
> - Know your **error budget**: which is the limit: noise, offset, leakage, or bandwidth? Each needs a different layout remedy.
> - Keep **high-impedance nodes tiny**. Op-amp inverting inputs come first.
> - Place converters on the analog/digital boundary over **one solid ground**.
> - The **reference** is an analog input. Treat its capacitor and ground as part of the ADC.
> - Below ~1 nA, surface leakage rules: guard rings, clean boards, no solder mask over the guard.
> - Below ~10 µV at DC, thermocouples rule: symmetric layout and no temperature gradients.

## 1. Set the target first

One LSB of an ADC with a 2.5 V range:

| Bits | LSB | What competes with it |
|---|---|---|
| 10 | 2.4 mV | Almost nothing; ordinary care |
| 12 | 610 µV | 1 A through 1 square of ground |
| 16 | 38 µV | 75 mA through 1 square; reference noise |
| 18 | 9.5 µV | Thermocouples, dielectric absorption |
| 24 (noise-free ~20) | 2.4 µV at 20 bits | Everything |

(1 square of 1 oz copper = 0.5 mΩ.)

## 2. Op-amp layout

Order of placement:

1. **Feedback and input resistors at the inverting input.** That node is a virtual ground with high sensitivity: extra picofarads reduce phase margin, and any coupled current appears at the output. Keep it a few millimetres long.
2. **Supply capacitors**: 100 nF at each supply pin, with short ground returns. Dual supplies need one each.
3. Feedback path short, on the same side as the op-amp.
4. Output series resistor (10-100 Ω) at the output pin when driving cable or capacitance.

- Do not run the output beside the non-inverting input.
- For **differential and instrumentation** amplifiers, make both input paths identical: same length, same vias, same parts, same neighbours. Imbalance turns common-mode noise into signal.
- Gain resistor of an instrumentation amplifier: directly at its pins. Stray capacitance there damages high-frequency common-mode rejection.
- Unused op-amps in a package: connect as followers to mid-supply. Do not leave them floating.

## 3. High-speed amplifiers

(roughly >50 MHz gain-bandwidth)

- **Remove ground and power copper beneath the inverting input, feedback parts and output pad**, on all nearby layers. 1 pF can cause peaking.
- Lower resistor values reduce the effect of stray capacitance.
- Supply capacitors: a small one (1-10 nF or 100 nF, 0402) right at the pin plus ~2-10 µF nearby.
- 0402 parts, no sockets, no long test leads.
- Current-feedback amplifiers: never put capacitance across the feedback resistor, and use the specified resistor value.
- **Transimpedance amplifiers**: photodiode as close as possible to the input. The feedback resistor's own parasitic capacitance (~0.1-0.2 pF) matters at MΩ values; two resistors in series help.

## 4. ADC layout

```text
   [sensor]-[RC filter]-[driver]-[R]-+-[ADC]====[33R]==== to MCU
                                     |   |
                                   [C0G] [Cref at pin]
   <------------- analog side ------------>|<--- digital side --->
                 one continuous ground plane beneath
```

1. ADC on the boundary; analog pins point to the analog area.
2. **Kickback filter** (the R and C0G/NP0 capacitor in front of a SAR ADC) right at the ADC input. The capacitor returns to the ADC's ground pin with the shortest path. Not X7R, which is voltage dependent and causes distortion.
3. **Reference capacitor at the REF pin**, before any other component. See section 5.
4. Supply capacitors at AVDD and DVDD.
5. AGND and DGND pins to the same plane, right at the chip. See `references/grounding.md` in the `pcb` skill.
6. Series resistors on the digital outputs, near the ADC.
7. **Conversion clock** routed as a sensitive analog signal. Clock jitter $t_j$ limits the SNR: $\text{SNR} = -20\log_{10}(2\pi f_{in}t_j)$. Keep it away from data lines.
8. Differential inputs matched and symmetrical.

For ADCs **inside a microcontroller**: filter at the pin, VDDA filtered by a bead or 10 Ω + 1 µF + 100 nF, VREF+ decoupled at the pin, and noisy GPIO kept off adjacent pins. Sample when the processor and switchers are quiet, if possible.

## 5. References

- A SAR ADC pulls charge from its reference on every bit decision. The capacitor at the REF pin (typically 10 µF ceramic, X7R, 0805) supplies it. Place it on the **same layer as the ADC, without vias**, wide traces.
- The return of that capacitor goes directly to the ADC's REFGND/AGND pin.
- The reference IC sits close by. Use Kelvin connections: separate force and sense traces if provided.
- Put it far from heat sources and off the bending axis of the board. Mechanical stress shifts precision references; a slot on three sides around the part isolates it.
- Star-route one reference to several converters. Do not daisy-chain.

## 6. DACs

- Same reference and ground rules as ADCs.
- Current-output DACs: transimpedance amplifier right at the output pin.
- Glitch energy couples from digital inputs. Keep the bus quiet during settling, or buffer it.
- Sense the output at the load for precision voltages.

## 7. Sensor front ends

| Sensor | Layout points |
|---|---|
| Thermocouple | Isothermal block: connector and cold-junction sensor on one shared copper area, away from heat. Matched traces, RC filter at the amplifier |
| RTD | 3- or 4-wire Kelvin right up to the connector. Ratiometric: reference resistor by the ADC |
| Strain gauge / load cell | Differential pair; excitation sense lines; ratiometric reference; RF filter at the connector |
| Photodiode | Guarded, very short, shielded from light and electric fields |
| Current shunt | Kelvin from the inner pad edges. See `references/special-circuits.md` in the `pcb` skill |
| Microphone (MEMS) | Quiet supply, away from fans and switchers. Follow the acoustic hole and gasket drawing |
| Temperature IC | Thermally coupled to what it measures: thermal pad to the target, slots around it to isolate from the board |
| IMU | Away from board edges, screws, and heat. Not in a region that bends. No copper asymmetry beneath, if the datasheet says so |
| Magnetometer | ≥10 mm or more away from currents, inductors, speakers and steel screws. Route supply currents as tight pairs |
| pH / ion / electrochemical | Low leakage, as in section 8 |

## 8. Low-leakage design

FR-4's surface resistance, clean and dry, is enormous, but with flux residue and humidity it can fall to $10^9$-$10^{11}$ Ω. With 5 V across $10^{11}$ Ω, 50 pA leaks. That ruins an electrometer input.

**Driven guard ring.** Surround the sensitive node with copper held at the **same voltage**. With no voltage difference, no leakage flows. Leakage from elsewhere ends in the guard.

```text
   +=========================+   <- guard ring, bare copper (no solder mask)
   ||  sensor pad o------o IN+ ||    driven to V(IN+) by a low-impedance source
   +=========================+
   +5 V trace  (its leakage ends at the guard)
```

- Guard potential: in an inverting or transimpedance stage, the **non-inverting input's potential** (often ground). In a follower, the **output**, optionally through a buffer.
- **Remove solder mask** over the guard. Leakage travels on the surface of the mask as well.
- Guard on **every layer** around the node: top, bottom, and inner copper beneath, plus a via fence (TI SBOU282A and ADA4530-1 practice).
- Microchip describes about a **1000-fold** leakage reduction with guarding.
- Guard cables as well: triaxial connectors, with the inner shield driven.
- Minimise the node. Use air wiring or PTFE standoffs below ~100 fA.
- Clean thoroughly after assembly (even "no-clean" flux), bake, and optionally coat. Never handle with bare fingers.
- Use C0G or film capacitors at the node, and low-leakage protection.
- Rogers and ceramic laminates have less leakage and dielectric absorption than FR-4.

## 9. Microvolt DC design

- **Thermocouples**: each junction of dissimilar metals creates voltage in a temperature gradient. Copper to Kovar or to solder can give several µV/°C to ~40 µV/°C.
  - Make both input paths identical, with the same number of joints at the **same temperature**.
  - Place matched parts side by side **along an isotherm**, perpendicular to heat flow.
  - Add dummy resistors to balance the junctions if necessary.
  - Shield from drafts.
- **Resistor self-heating**: orient precision resistors so that both ends sit at the same temperature.
- **Chopper amplifiers**: small residual spikes. Filter them, and keep input impedance low and balanced.
- **Copper resistance** drifts 0.39%/°C. Do not let trace resistance be part of a gain-setting network.

## 10. Analog supplies

- Feed analog from its own LDO. The LDO goes near the analog area, input filter before it.
- Check the op-amp's PSRR at the *switching frequency* of your converter; at 1 MHz it may be only 20-30 dB.
- Pick a switching frequency (or synchronise it) so that its harmonics lie outside the measurement band.
- Route analog supplies as wide traces or small islands above ground, never crossing the digital area.

## 11. Interference

- **Electric coupling** (from high $dv/dt$ into high impedance): shield with grounded copper, increase distance, lower the impedance.
- **Magnetic coupling** (from high $di/dt$ into loops): shrink both loops, rotate the inductor by 90°, increase distance. A copper plane helps above ~100 kHz but does little at 50/60 Hz.
- **RF rectification**: a phone's signal gets into the op-amp input and appears as DC offset. Small RC or ferrite filters at input pins and connectors, and small capacitors between the inputs.
- **Shield cans** over sensitive stages: provide the footprint on the first prototype.
- 50/60 Hz: keep mains wiring away, minimise the *input loop area*, use differential inputs.

## 12. Audio

- Codec on the analog/digital boundary; MCLK short with a series resistor.
- Microphone inputs: differential, short, guarded by ground copper.
- **Class AB amplifiers**: the supply currents are half-wave rectified and full of harmonics. Keep them in tight loops that do not share ground with the input stage. Star the input ground to the feedback reference point.
- **Class D amplifiers** are switchers: follow the `pcb-power` skill. Supply capacitors tight to the PVDD pins, output filter near the amplifier, speaker wires twisted.
- Sense the output at the speaker connector.
- Headphone jack ground: a wide, separate return, or a Kelvin sense to the amplifier, otherwise left and right channels crosstalk.
- Pop/click and hum usually come from ground routing. Draw the ground currents.

## 13. Checklist

- [ ] Error budget known, dominant error identified
- [ ] Inverting nodes only a few millimetres long
- [ ] Supply capacitors at every supply pin
- [ ] Differential paths symmetrical
- [ ] Reference capacitor at the REF pin, no vias
- [ ] C0G in signal path filters
- [ ] No digital traces or high currents in the analog region on any layer
- [ ] Guard ring with open mask on all layers around nA/pA nodes
- [ ] Matched thermocouple junctions for µV circuits
- [ ] RF filter at each analog input from a cable
- [ ] Test points outside sensitive nodes (on op-amp outputs)
