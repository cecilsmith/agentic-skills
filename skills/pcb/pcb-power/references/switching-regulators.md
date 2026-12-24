# Switching Regulators

> **Summary**
>
> - Find the **hot loop**: the path whose current switches on and off abruptly. Make it tiny, on one layer, with ground directly beneath.
> - **Buck**: hot loop is input capacitor + switches. **Boost**: hot loop is output capacitor + switch + diode.
> - Keep the **switch node** compact. It is the main electric-field source.
> - Keep the **feedback node** short, at the IC, away from the inductor and switch node.
> - Keep solid ground under the whole converter, including the switch node.
> - Start from the datasheet's layout and the evaluation board.

## 1. Finding the hot loop

1. Draw the current path when the main switch is **on**.
2. Draw it when the switch is **off**.
3. Mark every segment present in **only one** of the drawings. Those segments carry fast-edged current. Together they form the hot loop.

| Topology | Hot loop | Continuous (easier) side |
|---|---|---|
| Buck | Input cap → high-side switch → low-side switch/diode → input cap | Output |
| Boost | Output cap → diode/high-side → low-side switch → output cap | Input |
| Inverting buck-boost | Input cap → switch → diode → output cap | Neither |
| Four-switch buck-boost | Two loops: input side and output side | Neither |
| SEPIC / Ćuk | Switch → coupling cap → diode → (output cap) | Input |
| Flyback | Primary: input cap → transformer → switch. Secondary: winding → diode → output cap | Neither |

The inductor is never in the hot loop, so its position is less critical.

## 2. Buck layout, step by step

```text
        VIN copper          SW copper (compact)       VOUT copper
     +-------------+      +-----------+           +---------------+
     |             |      |           |           |               |
 in -|   [ CIN ]   |-VIN--|  IC / FETs|--SW--[  L  ]--+--[COUT]---- out
     |    ||||     |      |           |              |    ||||
     +----||||-----+--GND-+-----------+              +----||||----+
          GND copper on the top layer, many vias, solid GND beneath
                         | FB, COMP, SS  <- quiet side, AGND
```

1. **Input ceramic capacitor first.** On the same layer as the IC, touching the VIN and PGND pins, no vias in the path. Use a small 0.1-0.47 µF (0402/0603) nearest the pins, then the larger 10-22 µF. ROHM notes that the bulk input capacitor may sit ~2 cm away **if** the small one is at the pins; even 1 mm matters for the small one.
2. **Low-side diode** (non-synchronous parts), also on the same layer, tight to SW and GND.
3. **Inductor**, close to SW, so the switch-node copper is short.
4. **Output capacitors** next to the inductor's output, with their ground close to PGND but not inside the input loop. ROHM recommends keeping input- and output-capacitor grounds 1-2 cm apart.
5. **Bootstrap capacitor** at the BOOT and SW pins.
6. **Small-signal parts** at their pins, on the side away from SW and the inductor, returned to quiet AGND.
7. **Layer 2: uninterrupted ground** under everything.
8. **Thermal vias** under the exposed pad. See the `pcb-thermal` skill.
9. **Feedback trace** from the output capacitor, routed on the quiet side or on another layer with a ground plane between it and the switch node.

> **Modern symmetrical parts**
>
> Some regulators have VIN and PGND pins on **both** sides. Place an identical small capacitor on each side. The two loops' magnetic fields oppose and partly cancel.

## 3. Boost layout

Here the **output** capacitor carries the pulsed current. TI's order (SLVA773):

1. **Output ceramic capacitor** tight across the diode cathode (or high-side drain, VOUT) and the switch's PGND.
2. **Inductor and SW copper**, compact; snubber close to the switch.
3. **Input capacitor** near the inductor and the IC supply.
4. **Small-signal parts**.
5. **Ground** joined at one point.

> **Classic error**
>
> Applying the buck rule to a boost: a perfect input capacitor and an output capacitor 10 mm away. The result is large SW spikes and dead switches.

## 4. Other topologies

- **Inverting converters** built from buck ICs: the IC's "GND" is the *negative output*. The exposed pad and thermal copper sit at the negative rail, **not** at system ground. Place an extra capacitor directly from VIN to the IC's GND (that is, to −VOUT).
- **Four-switch buck-boost**: minimise both loops symmetrically, with the inductor between the two halves. Kelvin-route the current-sense resistor.
- **Flyback**: minimise the primary loop, the secondary loop, *and* the RCD clamp loop. Place the Y capacitor between primary and secondary grounds close to the transformer, with short leads. Keep the safety gap clear on all layers. See the `pcb-high-voltage` skill.
- **PFC boost**: the loop of switch, diode and high-frequency output film capacitor. The bulk electrolytic alone is not enough. Keep the sensing divider and current-sense lines away from the drain.
- **LLC and other resonant converters**: keep the resonant current loop compact and wide. Match symmetrical secondary paths.

## 5. The switch node

It carries high current **and** high $dv/dt$, so there is a compromise:

- Large enough for the current and some heat: a short, wide shape, not a trace.
- No larger than that. Do not use it as a heatsink pour. Cool through GND or VIN copper instead.
- Do not route it through layers, except deliberately in parallel for high current.
- Nothing sensitive beside or beneath it without a ground plane between.
- Keep **ground on layer 2 beneath it**. Cutting a hole there reduces capacitance slightly but cost 6 dB in TI's measurements (section 11).

## 6. Ground

- **PGND**: input capacitor ground, low-side source, output capacitor ground. Compact top-layer copper with many vias to the plane.
- **AGND**: feedback divider bottom, compensation, soft-start, timing resistor, VCC-capacitor as the datasheet directs. A small quiet area.
- Join AGND and PGND at **one place**: under the IC at the exposed pad, unless the datasheet says otherwise.
- With a solid layer-2 plane, returning AGND parts by their own vias to a quiet part of the plane next to the AGND pin also works.

## 7. Feedback and compensation

- The **divider sits at the IC**, not at the output. The long trace is then VOUT, which is low impedance. The FB node itself is high impedance and should be a few millimetres long.
- Sense VOUT **at the output capacitor or at the load**, after the inductor.
- Never route feedback under the inductor or beside SW.
- The feed-forward capacitor goes directly across the upper resistor.
- For remote or differential sensing, route the two sense lines as a close pair.
- For current-mode control with an external shunt, use Kelvin connections. See `references/special-circuits.md` in the `pcb` skill.

## 8. The inductor

- Prefer **shielded** (moulded or closed-core) parts. AN-2155 found shielding helpful.
- Leave a gap under the inductor's terminals on the component layer. No signal traces on the top layer between its pads.
- **Ground beneath the inductor: sources differ.** ROHM advises removing ground directly below to avoid eddy-current loss and reduced inductance. Many other guides, and TI's EMI measurements, favour keeping an unbroken layer-2 plane. *Recommendation:* with a shielded inductor and an inner ground plane, **keep the plane**. Clear only the top layer. Remove copper beneath only for unshielded or open-core inductors, or when the datasheet requires it.
- Orient the terminal connected to the start of the winding (dot) towards SW, if marked. That puts the noisiest layer inside.
- Keep two regulators' inductors apart or at 90°.

## 9. Snubbers, bootstrap and gate resistors

- **RC snubber**: directly from SW to PGND **at the low-side switch**, not across the far end of the node. A snubber with long leads does nothing.
- **Boot resistor** (0-10 Ω in series with the bootstrap capacitor): slows the rising edge. Always provide the footprint.
- **External gate resistors**: at the gate.
- Provide snubber footprints on every first revision, unpopulated.

## 10. Input and output filtering

- An input LC filter reduced *radiated* emissions by up to 20 dB in AN-2155 (on a converter fed by short battery wires), and it helps conducted emissions too. Place it **away from the inductor** and near the input connector, so noise cannot couple around it.
- The filter's output impedance must be well below the converter's input impedance, or the system oscillates. Damp it with a bulk electrolytic or an RC branch.
- For very quiet outputs, add a second-stage LC or an LDO after the converter, located near the load.

## 11. What matters most, measured

TI AN-2155 changed one thing at a time on a buck converter:

| Change | Effect |
|---|---|
| Input LC filter | Up to 20 dB lower radiated emissions |
| Removing ground under the switch node | **6 dB worse** |
| Adding ground planes | 4 dB more margin |
| Moving input capacitors close | Several dB better, 3.6 V less switch-node spike |
| Shielded inductor | Clear improvement |
| Doubling switch-node length | < 1 dB |
| Rounded instead of square corners | < 1 dB |

So spend effort on the input capacitor and the ground plane, not on corner shapes.

## 12. Linear regulators

- Input and output capacitors at the pins. The output capacitor's ESR and distance affect stability.
- Dissipation is $(V_{in}-V_{out})\times I$. Give the tab real copper; check which net the tab is.
- For low-noise LDOs, keep the noise-reduction pin's node small, and sense at the load.
- After a switcher, place the LDO near the load. LDO rejection falls at high frequency, so it will not remove switching spikes. Filter those with an LC or a bead and capacitor first.

## 13. Charge pumps and multiphase

- **Charge pump**: the flying capacitor and both supply capacitors carry pulses. All tight to the IC, on the same layer.
- **Multiphase**: repeat an identical layout for each phase. Match current-sense routing. Give each phase its own input ceramics. Place phases around the load to share spreading resistance.
- **Synchronised converters** should not share input-loop copper.

## 14. Symptoms and likely layout causes

Measure before changing anything: use a probe with a spring ground tip at the part. A long ground lead adds ringing that is not there.

| Symptom | Likely layout cause | First things to try |
|---|---|---|
| Switch node overshoots or rings at tens to hundreds of MHz | Hot-loop inductance: input capacitor (buck) or output capacitor (boost) too far from the switches, or vias in the loop | Small ceramic at the pins on the same layer; RC snubber at the low-side switch; boot resistor to slow the edge |
| Output jitters, duty cycle unstable, or oscillates | FB node long or beside SW or the inductor; divider ground shared with power current. Also check compensation, which is not layout | Divider at the IC; sense after the output capacitor; return the divider to quiet AGND |
| Resets or brown-outs on a load step or at plug-in | Input filter rings with the converter's negative input impedance; long input cable with only low-ESR ceramics | Damp with a bulk capacitor that has some ESR, or an RC branch |
| Low-side FET fails, or both FETs conduct | Miller turn-on: long low-side gate loop, high turn-off resistance | Shorten the gate loop; route gate with its source return; lower turn-off resistance |
| High-side driver latches up or resets | Switch node swings below ground (VS undershoot) through low-side loop inductance | Tighten the low-side loop; take VS from the high-side source; add the small VS resistor the datasheet suggests |
| IC or FET runs hot at modest load | Thermal pad starved of vias or copper; slow edges from a weak or long gate drive | Via array under the pad, unbroken copper on the far side; see the `pcb-thermal` skill |
| Current limit trips early, or current reading is wrong | Shunt sensed from the current path, not by a Kelvin pair | Kelvin sense from the inner pad edges; see `references/special-circuits.md` in the `pcb` skill |
| Fails radiated or conducted emissions | Hot loop, switch-node area, missing input filter | Load the `pcb-emc` skill; section 11 above ranks the fixes |

Half-bridge and motor-drive versions of these causes are in `references/motor-drives-and-gan.md`.

## 15. Checklist

- [ ] Hot loop identified and drawn
- [ ] Hot-loop capacitor on the same layer as the switches, no vias in the path
- [ ] Solid ground on layer 2 under the entire stage
- [ ] SW copper short and compact, nothing sensitive near it
- [ ] FB divider at the IC; FB sensed after the output capacitor
- [ ] No traces under the inductor on the component layer
- [ ] AGND joined at one point
- [ ] Thermal vias under the pad (0.3 mm holes, ~1.0-1.2 mm pitch)
- [ ] Snubber and boot-resistor footprints present
- [ ] Copper and vias sized for peak current
- [ ] Compared side by side with the evaluation board
