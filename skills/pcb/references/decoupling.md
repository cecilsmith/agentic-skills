# Power Distribution and Decoupling

> **Summary**
>
> - A decoupling capacitor is a **local current source** for fast edges. Its usefulness is limited by **loop inductance**, not by capacitance.
> - Default: one 100 nF capacitor per supply pin, smallest practical package, right at the pin, with its own short, wide connection to ground. Add one 1-10 µF per rail per IC, plus bulk where power enters.
> - Capacitor → via → plane must be short. Two vias beside the pads beat two vias at the end of traces.
> - Ceramic capacitors lose much of their value under DC bias. Check the curve.
> - For processors and FPGAs, design to a **target impedance**.

## 1. What the power network has to do

An IC draws current in pulses. Different parts of the network respond on different time scales:

| Frequency | Who supplies the current |
|---|---|
| DC to ~100 kHz | Voltage regulator |
| ~100 kHz to ~1 MHz | Bulk capacitors (10-1000 µF) |
| ~1 to ~50-100 MHz | Ceramic capacitors on the board |
| ~100 MHz to ~1 GHz | Plane-pair capacitance, package capacitors |
| Above ~1 GHz | On-die capacitance (outside your control) |

Board capacitors cannot help much above a few hundred MHz, because package inductance stands between them and the die.

## 2. Target impedance

$$
\boxed{\, Z_{\text{target}} = \frac{V_{DD}\times \text{ripple fraction}}{\Delta I} \,}
$$

**Example.** 1.0 V core, 3% ripple, 5 A step: $Z = 0.03/5 = 6$ mΩ. The network must stay below 6 mΩ from DC to the frequency where the package takes over (typically 20-100 MHz).

One capacitor cannot do that; several in parallel can, because $n$ capacitors divide both ESR and mounting inductance by $n$.

> **When to bother**
>
> For a microcontroller drawing 50 mA, follow the datasheet capacitor list. For an FPGA, SoC or anything drawing amps at ~1 V, use the vendor's PDN tool or a simulator.

## 3. The real capacitor

A capacitor is $C$ in series with ESR and ESL. It is capacitive below self-resonance and **inductive above**:

$$
f_{\text{SRF}} = \frac{1}{2\pi\sqrt{LC}}
$$

With 1 nH total mounted inductance, 100 nF resonates at ~16 MHz and 10 nF at ~50 MHz. Above resonance, only inductance matters, so **a 100 nF and a 10 nF in the same package and mounting perform the same**.

> **The "100 nF + 10 nF + 1 nF" habit**
>
> Mixing decade values in parallel can create **anti-resonance**: the inductance of the larger one resonates with the capacitance of the smaller, giving an impedance *peak*. Several identical 100 nF capacitors are usually better. Follow a datasheet that asks for specific small values (RF parts do), since the vendor tuned them.

**DC bias derating.** A 10 µF, 6.3 V, 0402 X5R at 5 V may keep only 2-4 µF. Check the manufacturer's curve, choose a higher voltage rating or a larger package, and avoid Y5V/Z5U.

## 4. Mounting inductance

Total loop inductance = capacitor ESL + pads and traces + vias + plane spreading. From best to worst:

```text
 A) via in pad           B) vias at pad sides      C) vias at pad ends     D) long traces
   [(o)]  [(o)]             [ ]  [ ]                o-[ ]  [ ]-o           o----[ ]  [ ]----o
  (filled, capped)          (o)  (o)
  ~0.5 nH                  ~0.7-1 nH               ~1-1.5 nH               ~3 nH and up
```

(Values are typical orders of magnitude for 0402 parts near a plane.)

- Put the power and ground vias **close to each other**. Their opposing currents cancel.
- Keep trace from pad to via under ~0.5 mm and as wide as the pad.
- **Two vias per pad** help in demanding cases. TI requires at least two per DDR4 bypass capacitor.
- **Never share** a via between capacitors.
- Smaller packages have lower inductance: 0402 or 0201 for high frequency. Reverse-geometry (0306) and three-terminal parts go lower.
- Place high-frequency capacitors on the side **closer to the planes** they use.

## 5. How close is close enough

- **No planes, or planes far apart (two-layer, and most four-layer boards):** place the capacitor **right at the pin** and route capacitor to pin directly. Trace inductance is ~0.3-0.8 nH/mm, so 5 mm destroys its value.
- **Closely spaced power-ground planes (≤0.1 mm, up to ~0.25 mm):** the plane pair adds only ~0.13 nH per square, so exact location matters less than the capacitor's own via inductance. Hubing's work, cited by Altium, puts the threshold near 10 mil (0.25 mm) of plane spacing. Capacitors anywhere near the IC then work together.

Altium's example: 125 mm of trace gives ~28 nH in total, while the same distance through a tight plane pair gives ~3.3 nH, nearly all of it mounting.

## 6. Choosing capacitors

| Role | Value | Type | Placement |
|---|---|---|---|
| Per supply pin | 100 nF | X7R 0402 / 0201 | At the pin |
| Per IC, per rail | 1-10 µF | X5R/X7R 0402-0805 | Within ~5-10 mm |
| Per rail, bulk | 22-100+ µF | Ceramic, polymer, or electrolytic | Near the regulator and heavy loads |
| Board input | 47-470 µF with some ESR | Electrolytic / polymer | At the connector |
| RF or PLL supply | As the datasheet says (e.g. 10 pF + 100 nF) | C0G + X7R | Smallest at the pin |

Low-ESR ceramics alone on a long input cable can ring to **twice the input voltage** when plugged in live. An electrolytic with some ESR, or a TVS, damps this.

## 7. Layout patterns

**Pin with an adjacent ground (common QFP/QFN).** Current order: plane → capacitor → pin. Bring power to the capacitor first, then on to the pin.

```text
   power via (o)==[ C ]==(o) ground via
                   |   |
                 ==VDD GND==      <- IC pins, on the same layer, short and wide
```

**QFN with a ground pad.** Put the capacitor at the VDD pin and return its ground side through a via to the plane, right beside the exposed-pad ground vias.

**BGA.** Place small capacitors on the opposite side, directly beneath the power balls, sharing the via field. TI's DDR4 guide wants them within 150 mil (3.8 mm) of the balls.

**Priority when there is no room for everything.** The smallest capacitor closest, the bulk further out. Core and PLL/analog supplies get the best spots.

> **Do not**
>
> - connect the capacitor to the pin through a thin 0.15 mm trace;
> - put the capacitor on the far side of the via from the pin, so that the pin draws from the plane and bypasses the capacitor;
> - put all the capacitors on one side of a large IC.

## 8. Planes and power routing

- A power plane next to a ground plane at 0.1 mm gives ~37 pF/cm²: small, but almost inductance-free. Its main benefit is **low spreading inductance**.
- **Splitting a power plane** between rails is fine. **Splitting ground is not.** Fast signals on the layer next to a split power plane must not cross the split.
- Do not overlap a noisy power shape with an unrelated quiet ground or supply on the adjacent layer; the overlap is a coupling capacitor (TI SCAA082A, SNLA426).
- Without planes, route power as **wide traces over ground** or use the bottom-layer ground. TI SZZA009 recommends power and ground traces with length:width ≤3:1 and ground routed directly beneath power.
- Feed sensitive loads **from the source outward (star)**, so motor or relay current does not flow through the ADC's supply trace.
- Check for **necking**: rows of via anti-pads can choke a plane under a BGA. Look at the actual filled copper.

## 9. Ferrite beads and filtering

A bead is an inductor at low frequency and a resistor at high frequency. With a ceramic capacitor it forms an LC filter that can **ring or amplify** noise near resonance, often between 100 kHz and several MHz.

- Use beads for genuinely sensitive low-current supplies (PLL, ADC analog supply, RF), as the vendor suggests.
- Damp them: add a larger capacitor with ESR, or a small series resistor (1-10 Ω) instead of a bead for low-current rails. An RC filter cannot peak.
- Check saturation: bead impedance can fall by more than half at 30-50% of rated current.
- **Do not put a bead in series with a digital core supply**; it raises the impedance you are trying to lower.
- **Do not put a bead in a ground connection** unless a vendor's reference design requires it.
- Place the filter so that input and output copper do not run beside or over each other, or noise couples around it.

## 10. Power entry

Order at the connector, physically in line:

**Connector → fuse → TVS → reverse-polarity protection → (common-mode choke / LC filter) → bulk capacitor → regulators**

- The TVS connects with short, wide copper to the ground that the surge returns to.
- Keep the filtered side away from the unfiltered side.
- Size everything upstream for fault current until the fuse opens.
- Bring input power and ground in side by side, not from opposite ends of the board.

## 11. DC drop and remote sensing

- Budget 1-2% of the rail for copper drop. At 1 V and 10 A, 1% is 10 mV, so total resistance must be under **1 mΩ**, or two squares of 1 oz copper.
- Take the regulator's feedback from the **load**, not from the regulator output, when current is high. Route sense lines as a pair, away from switching nodes.
- Both supply **and ground** drop count.
- A 0.3 mm via is ~1-1.5 mΩ, so use many in parallel on high-current rails.

## 12. Cheat sheet

| Question | Answer |
|---|---|
| How many 100 nF? | One per supply pin |
| What package? | 0402 by default, 0201 under BGAs |
| How far? | Touching distance; ≤2 mm on 2-4 layer boards |
| Vias? | One or two per pad, never shared, beside the pad |
| Which value? | Largest value in the smallest package at adequate voltage derating |
| Mixed decades? | Avoid, unless specified by the vendor |
| Bulk? | At the entry, at each regulator, and at each heavy load |
