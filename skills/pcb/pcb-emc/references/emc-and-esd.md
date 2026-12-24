# EMC and ESD

> **Summary**
>
> - Think **source → path → antenna**. Cables are the antennas. Your job is to keep noise off them.
> - Solid ground, slow edges, small loops, and filtering at connectors solve most emission problems.
> - ESD: the **TVS is the first thing** the connector pin meets, with an almost zero-length connection to ground.
> - Spend effort on the reference plane and connectors. Many popular EMC rules (20H, guard traces, split planes) give little or cause harm.

## 1. How failures happen

| Test | Typical cause on the board |
|---|---|
| Radiated emissions 30-300 MHz | Common-mode current on cables |
| Radiated emissions >300 MHz | Clock harmonics from traces, slots, ICs, heatsinks |
| Conducted emissions 150 kHz-30 MHz | Switching regulator ripple current, no input filter |
| ESD | Discharge current passing through signal ground or reset lines |
| Radiated immunity | RF rectified in analog inputs, resets |
| Fast transients (EFT), surge | Poor supply and I/O protection |

A cable longer than about 1/10 wavelength radiates well. For 100 MHz that is 30 cm. A few µA of common-mode current is enough to exceed class B limits.

## 2. Reducing emissions

In order of value:

1. **Solid ground plane adjacent to every signal layer.**
2. **Slow the edges.** Lower drive strength, series resistors on clocks.
3. **Tight converter loops.** See the `pcb-power` skill.
4. **Clocks short**, away from edges and connectors, on inner layers if available.
5. **Decoupling** right at the pins.
6. **Place all connectors along one side**, so that noise voltage across the board does not drive cables against one another.
7. **Bond to chassis at the connectors.**
8. **Filter cables** that carry slow signals.
9. **Spread-spectrum clocking**, if permitted by the interface.
10. Stitch outer pours and board edges.

Other sources: **heatsinks** couple capacitively to a chip and radiate; ground them at several points or keep them small. **Unterminated unused traces and copper islands** resonate; remove or ground them.

## 3. Connector zone

```text
  edge |  connector | [TVS] | [filter / CMC] |   <- 5-10 mm strip   |  circuit
       |  shield to |  to ground plane by    |  no unfiltered nets  |
       |  chassis   |  several vias          |  run alongside       |
```

- Protection first, then filter, then the circuit.
- **Do not let clean and dirty traces run parallel**, or noise and ESD couple around the protection.
- No high-speed circuits or clocks within ~10-20 mm of the connector, unless they use it.
- Signals for inside the box should not run through the I/O area.
- Every external pin has a decision: ESD part, filter, series resistor, or a documented reason why not. Include buttons, card slots, displays, and screws that users can touch.

## 4. Filters

| Signal | Filter |
|---|---|
| DC supply | Common-mode choke + capacitors, or LC with damping |
| Slow signals (<100 kHz) | R 100 Ω-1 kΩ + C 1-10 nF |
| Moderate digital | Series 22-100 Ω, or bead + 47-100 pF |
| USB 2.0, CAN, Ethernet | Common-mode choke designed for it |
| Multi-gigabit | Only a rated low-loss common-mode choke, if at all |

- The capacitor's ground connection decides performance: each to the plane (or chassis) by its own short via.
- Input and output of a filter on opposite sides of it, with **no copper overlap** between them.
- No ground plane beneath a mains or power common-mode choke, to avoid capacitance across it.
- Y capacitors to chassis: short and wide.

## 5. ESD physics

An 8 kV contact discharge (IEC 61000-4-2) rises to ~30 A in ~1 ns. TI SLVA680A gives the voltage at the protected pin as

$$
V = V_{br} + R_{dyn}\,I + L\frac{di}{dt},\qquad \frac{di}{dt}\approx 4\times10^{10}\ \text{A/s}
$$

**0.25 nH adds 10 V.** One via (~1.3 nH) in series with the TVS adds ~50 V. So the path's inductance matters more than which TVS you choose.

## 6. TVS layout

```text
   GOOD:  connector o======[TVS pad]=======o IC        trace runs THROUGH the pad
                              |
                             GND, several vias right at the pad

   BAD:   connector o========+=============o IC        stub to the TVS
                             |
                             +---[TVS]--via--long trace--GND
```

1. As **close to the connector** as assembly rules allow; the IC well away.
2. Signal routed **through the TVS pad**; no stub.
3. **No via between connector and TVS.** If unavoidable, go through the TVS pad first and then to the via that leads to the IC.
4. TVS ground pad: direct pour on the same layer, a via adjacent to the pad and more nearby, to a solid plane. **No thermal relief.**
5. Nearby chassis connection or screw is good for draining the current.
6. No unprotected trace alongside the connector-to-TVS section: it picks up the pulse.
7. Corners ≤45° or curves in that section.
8. Series resistance *after* the TVS (10-100 Ω, if the signal allows) helps the internal protection of the IC survive.

Choose: standoff voltage ≥ signal maximum, clamp voltage below what the IC survives, capacitance suited to the data rate (<0.5 pF at 5 Gbit/s+), bidirectional for signals that go negative.

## 7. Surge and fast transients

- **EFT** (kV bursts of 5/50 ns) enters over cables. Common-mode chokes and capacitors to chassis at the connector.
- **Surge** (1.2/50 µs, up to hundreds or thousands of amps) needs *energy* handling: gas tube or MOV → series impedance → TVS. Copper paths must be **wide and short**: ≥2-3 mm for low-voltage lines, more for mains.
- Keep surge current out of the signal ground. Route from connector to protective device to chassis/earth directly.
- Automotive: load dump, reverse battery, cold crank. TVS sized to ISO 16750-2 / ISO 7637-2.

## 8. Making the board immune

- **Reset, boot and interrupt pins**: short traces, pull-up, 100 nF or as specified at the pin, away from connectors and board edges. ESD resets are the most frequent complaint.
- Unused inputs to a defined level.
- Fill open areas with stitched ground, so a discharge has somewhere to go.
- A ground ring around the board edge, stitched and with exposed mask, provides an intended landing place for ESD on plastic products. Keep it connected to ground at many points or via the connector region. Do not let it form a single-ended loop antenna.
- Firmware: watchdog, retries, sanity checks.

## 9. Shielding

- An enclosure is only as good as its longest **slot**. Slot length should be <λ/20: 15 mm at 1 GHz.
- Cables penetrating a shield must be filtered or have their shield bonded all the way round at the wall.
- Board-level cans: see the `pcb-rf` skill.

## 10. Myths and weak rules

| Claim | Verdict |
|---|---|
| "Split analog and digital ground for EMC" | Usually harmful. LearnEMC lists it among the worst guidelines |
| "20H rule: pull the power plane in by 20× the dielectric height" | Studies show little and inconsistent benefit. Edge stitching is better |
| "90° corners radiate" | Negligible below several GHz |
| "Guard traces are needed beside clocks" | Spacing and a near plane do more |
| "3W spacing" | Useful when W ≈ h. Height is what counts |
| "Mix 100 nF, 10 nF, 1 nF at each pin" | Same package gives the same inductance; may cause anti-resonance |
| "Ferrite beads on every supply" | May add ringing and starve digital ICs |
| "Rounded switch-node copper lowers EMI" | <1 dB in TI's test |

## 11. Debugging a failure

1. Find the **frequency**. Harmonics' spacing gives the source clock: peaks every 25 MHz → 25 MHz clock.
2. Unplug cables one at a time. If the level drops, it is common-mode on that cable.
3. Clamp a ferrite around the cable. If it helps, add filtering or a better chassis bond there.
4. Near-field probe: locate the loop or IC.
5. Try: lower drive strength, larger series resistors, copper tape over slots, extra capacitors, better shield contact.
6. Fix one thing at a time and record the change in dB.

Pre-compliance test early with a current clamp on cables and a cheap spectrum analyser.

## 12. Checklist

- [ ] Solid reference beneath every fast trace
- [ ] Connectors on one side; none across the board from another
- [ ] Every external net has ESD protection or a reason
- [ ] TVS in line, no stubs, ground vias at the pad
- [ ] Filter in and out separated
- [ ] Shields and chassis bonded at connectors, wide and short
- [ ] Clocks: series resistors, short, away from edges
- [ ] Reset and boot nets short and filtered
- [ ] No floating copper or heatsinks
- [ ] Footprints for optional chokes, capacitors, snubbers, shield can
