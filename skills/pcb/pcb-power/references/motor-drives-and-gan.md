# Motor Drives, Gate Drivers and GaN

> **Summary**
>
> - A half-bridge has two critical loops: the **power loop** (bus capacitor → high FET → low FET → capacitor) and the **gate loops** (driver → gate → source → driver). Minimise both and keep them from sharing copper.
> - Route each gate trace **together with its own source return**. For the high side, the return is the switch node, not ground.
> - Bus capacitance goes **at each half-bridge**. Bulk goes at power entry.
> - GaN needs total loop inductance under ~0.5 nH: capacitors beside the FETs, with the return on inner layer 1 directly below.

## 1. The half-bridge

```text
        VBUS ----+-----------+
                 |           |
               [HS FET]    [Cbus]     POWER LOOP = Cbus -> HS -> LS -> Cbus
   SW ===========+           |        (carries the full di/dt)
   (to motor)    |           |
               [LS FET]      |
                 |           |
        PGND ----+--[Rsh]----+
```

Two parasitic inductances cause most trouble:

- **Power-loop inductance** $L_{loop}$: overshoot of $L\,di/dt$ above VBUS on the switch node. It can break down the FETs.
- **Common-source inductance** $L_{cs}$: inductance shared by the gate loop and the power loop. Load current through it opposes the gate drive, which slows switching, and it can turn a FET back on. Eliminate it by taking the driver's return **from the source pin itself** (Kelvin source).

TI SLVA959B shows two arrangements: **stacked** (HS above LS) and **side by side**. Either is good if the bus capacitor closes the loop tightly across both FETs.

## 2. Gate-drive loop

- Driver close to its FETs: ideally under 20 mm, much less for fast parts.
- **Gate trace ≥0.5 mm (20 mil) wide** (SLVA959B). Peak gate currents are amps, and inductance is the enemy.
- Route gate and return as a pair: side by side, or on adjacent layers.
  - High-side gate ↔ **switch-node (source) return**.
  - Low-side gate ↔ **source/PGND return**.
- Gate resistor near the gate. Use separate turn-on/turn-off resistors with a diode if needed. Always include the footprint, so you can tune edge rate later.
- Gate-source pull-down (10-100 kΩ) at the FET.
- Avoid vias in the gate path; use two in parallel if unavoidable.
- Keep the gate loops at right angles to, or away from, the power loop.
- Driver supply capacitor directly at the driver. TI's gate-drive guide suggests it be ~10× the bootstrap capacitor.
- Connect the driver's **COM pin to power ground** and its logic **GND to the controller's signal ground** where both exist (SLUA618A).

> **Miller turn-on**
>
> When the switch node rises quickly, current through $C_{GD}$ of the low-side FET flows into its gate loop. If the loop's impedance is high, $V_{GS}$ rises above threshold and both FETs conduct (shoot-through). Low turn-off resistance and a short low-side gate loop prevent it.

## 3. Bootstrap circuit

The bootstrap capacitor recharges in short, high-current pulses through: driver supply capacitor → diode → bootstrap capacitor → **low-side FET** → ground → supply capacitor. Keep this loop small as well.

- Bootstrap capacitor at the driver's VB/VS (BST/SW) pins.
- Diode and supply capacitor beside it.
- VS (switch-node sense) trace goes to the **high-side source**, not to a convenient spot on the SW pour.
- If VS undershoots below ground during freewheeling, some drivers latch up. Reduce low-side inductance and add a small resistor in VS if the datasheet suggests it.

## 4. Bus capacitance

| Capacitor | Location | Purpose |
|---|---|---|
| 0.1-1 µF ceramic (X7R, or film at high voltage) | Directly across **each** half-bridge | High-frequency loop |
| Several 4.7-22 µF ceramics | Beside each half-bridge | Ripple |
| Electrolytic bulk | At the power input, with multiple vias | Wiring inductance, regenerated energy |

- SLVA959B: driver bypass capacitor within 0.5 cm, connecting copper with length:width ≤3:1, no vias between capacitor and IC.
- A decelerating motor pushes current **back** into the bus. Size bulk capacitance or a clamp for it.

## 5. Current sensing

- **In line** with the power stage: the shunt must not force the power loop to detour.
- **Kelvin connection** from the inner edges of the shunt pads. Route both sense traces as a tight pair to the amplifier, from one pad pair only. See `references/special-circuits.md` in the `pcb` skill.
- Filter at the amplifier inputs: series resistors and ~1 nF across them.
- Keep the pair away from SW and gate traces, with ground beneath.
- For low-side shunts, connect the amplifier's reference where the datasheet says, normally by its own trace to the shunt's ground side.
- Shunt inductance matters above ~50 A/µs. Use wide, short, low-inductance (reverse-aspect) shunts.

## 6. Three-phase boards

- Lay out **one excellent half-bridge** and replicate it.
- Bus copper runs across all phases on one layer, with ground on the adjacent layer: a low-inductance laminated bus.
- Each phase has its own ceramics. Do not make one phase share another's.
- Phase outputs leave on the side opposite the bus.
- MCU, encoder and Hall connections stay on the logic side with their own ground region.
- Hall and encoder inputs: RC filter and ESD parts at the connector; do not run them beside phase wires.

```text
  [Power in + bulk]=====VBUS / PGND laminated copper=====
        |  HB-U  |   |  HB-V  |   |  HB-W  |
           ||           ||           ||
         phase U      phase V      phase W  -> motor connector
  ----------- quiet boundary (no phase copper beyond) ----------
        gate driver logic side | MCU | sensors
```

## 7. Integrated motor drivers

- The thermal pad does the cooling: solid ground beneath, many vias (8 mil hole, 20 mil pad in SLVA959B), **no thermal relief**.
- Do not cut the top-layer thermal copper with traces. Bring signals out on the other sides.
- Charge-pump flying and reservoir capacitors tight to the pins.
- Wide, equal copper for each output.
- **Stepper drivers**: sense resistors tight to the pins, each with direct ground vias.

## 8. GaN

GaN FETs switch in ~1-5 ns with almost no avalanche rating, so layout *is* the design. From EPC's WP010:

| Loop inductance | Consequence |
|---|---|
| 0.4 nH | ~30% overshoot |
| 1.6 nH | ~100% overshoot |
| 2.9 nH vs 0.4 nH | More than 4 points of efficiency lost |

**Optimal layout** (up to ~65% less inductance than the best plain lateral or vertical layouts):

```text
 Top layer:      [Cbus] [HS FET] [LS FET]        current ->
                   |                  |
 Inner layer 1:  <=========== return directly beneath ====   (thin dielectric)
```

1. Bus capacitors, high FET and low FET in a line on the top layer.
2. Return current on **inner layer 1 directly beneath**, in the opposite direction, so the fields cancel.
3. Layer 1-2 dielectric as **thin** as you can order (0.1 mm or less).
4. Interleaved SW and GND vias.
5. Gate loops very short, with their return on the adjacent layer. Separate Kelvin source connection. Watch the gate's absolute maximum: 5 V drive against a 6 V limit on many parts.
6. Low-inductance gate resistors (0402 or smaller).
7. Probe with a spring-tip ground, and lay out a small coax (MMCX) test point. A long ground lead shows ringing that is not there.

Chip-scale GaN parts need exact solder-mask-defined pads and fine clearances. Follow the vendor's footprint precisely.

**Pulsed laser drivers (LiDAR)** use the same layout: tens of amps within 1-3 ns, so loop inductance under 1 nH. GaN FET, capacitors and laser in one loop on the top layer with the return directly beneath; many small C0G capacitors in parallel. Put the receiver (APD + TIA) at the opposite end, shielded, with its own supply filter.

## 9. SiC and high-voltage IGBT stages

- $dv/dt$ of 50-100 V/ns pushes current through every parasitic capacitance. Use gate drivers with high common-mode transient immunity (≥100 V/ns).
- Keep the high-side driver's *whole* secondary region over its own source potential plane, not over ground. No overlap between primary and secondary copper on any layer, because the overlap is a coupling capacitor bypassing the isolator.
- Use the Kelvin source pin of four-lead packages.
- Negative turn-off bias capacitors sit at the driver.
- Desaturation sense: keep the trace short, with its filter capacitor at the driver pin.
- Clearances per the `pcb-high-voltage` skill.

## 10. Parallel MOSFETs

- Equal **power-path** length for each device (symmetry matters more than closeness).
- A separate **gate resistor for each** FET, right at its gate, to stop parasitic oscillation.
- Equal gate trace lengths from the driver, in a tree.
- Same thermal environment; the coolest device takes more current when switching at low threshold.
- Feed bus current from one end and take the load from the opposite end, so every path has the same total length.

## 11. Protection and inductive loads

- **Flyback diodes** for relays and solenoids sit at the *driver or connector*, with a short loop. That keeps the decaying current local.
- Relay contacts switching mains: keep clearances, and put the snubber at the contacts.
- Motor cables radiate. Provide pads for common-mode chokes and small capacitors to chassis at the output connector.
- Use a TVS on VBUS near the FETs for supply disconnect and regeneration.

## 12. Checklist

- [ ] Ceramic capacitor directly across each half-bridge
- [ ] Power loop over an adjacent-layer return
- [ ] Gate and source return routed as pairs, ≥0.5 mm wide
- [ ] Gate resistor and pull-down at each FET
- [ ] Bootstrap loop compact; VS taken from the high-side source
- [ ] Shunt sensed by Kelvin pair from the inner pad edges
- [ ] Phase copper and vias sized for RMS and stall current
- [ ] Logic region free of motor current
- [ ] Snubber footprints across each FET
- [ ] Test points for VGS, SW, VBUS with a nearby ground
