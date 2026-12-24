# Stackup and Controlled Impedance

> **Summary**
>
> - Give **every signal layer an adjacent, solid ground plane**, with a thin dielectric (0.1-0.2 mm).
> - Default to **four layers: SIG / GND / GND (or PWR) / SIG**. The price gap over two layers is small next to a respin.
> - Get dielectric thicknesses from your fabricator, calculate widths in their calculator, and state the target impedance in the fabrication notes.
> - On a 1.6 mm two-layer board a 50 Ω trace is ~2.8 mm wide. On a four-layer board it is ~0.2-0.37 mm. That alone often decides the layer count.

## 1. What a stackup is made of

- **Core**: rigid laminate with copper on both sides, already cured.
- **Prepreg**: partly cured glass and resin that bonds layers during pressing.
- **Copper**: outer layers usually start at ½ oz and are plated to ~1 oz; inner layers are often ½ oz.
- **Glass style** (1080, 2116, 3313, 7628): sets thickness and resin content, and so $\varepsilon_r$.

In a common four-layer 1.6 mm board, the outer dielectrics are thin prepreg (0.1-0.2 mm) and the middle core is thick (~1.0-1.2 mm). So the outer layers couple tightly to L2 and L3, while **L2 and L3 barely couple to each other**.

## 2. Rules for a good stackup

1. Every signal layer is adjacent to at least one **continuous plane**, preferably ground.
2. The dielectric between signal and plane is **thin**. This cuts crosstalk, radiation and loop inductance together.
3. Power planes sit **next to a ground plane**, closely spaced, if you want useful plane capacitance.
4. Fast signals change layers between layers that share a reference, or have ground vias beside the transition.
5. Two adjacent signal layers with no plane between them are avoided, or routed orthogonally and spaced apart. TI's DDR guide requires their spacing to be more than 3× the distance to their planes.
6. The stack is **symmetric** about the centre in copper weight and dielectric. Otherwise the board warps.

## 3. How many layers

| Situation | Layers |
|---|---|
| Slow MCU, LEDs, simple power, no radios | 2 |
| Anything with USB 2.0, a radio, a switcher near sensors, or EMC certification | 4 |
| One BGA processor with modest DDR; dense mixed-signal | 6 (TI's stated minimum for DDR4 and for its PCIe parts) |
| Several fast interfaces plus DDR | 8 |
| Large BGAs, wide memory, 10G+ | 10-16+ |

Estimating from BGA escape: each signal layer escapes about two rows of balls. See the `pcb-bga` skill.

## 4. Recommended stackups

### Two layers

| Layer | Use |
|---|---|
| Top | Components, signals, power as wide traces |
| Bottom | **Ground**, with only short jumper traces |

If the bottom must carry traces, keep them short and stitch ground around them on both sides so the ground forms a **grid**. TI SZZA009 describes gridded ground as the fallback when a plane is impossible. A thinner board (0.8 mm) halves the loop height.

### Four layers

| Layer | Option A (default) | Option B |
|---|---|---|
| L1 | Signal + parts | Signal + parts |
| L2 | **GND** | **GND** |
| L3 | **GND** (power routed as pours on L1/L4) | Power plane |
| L4 | Signal + power | Signal |

- **Option A** gives both signal layers a ground reference, and a signal changing from L1 to L4 only needs a ground via next to it. Best for EMC, RF, and mixed-signal boards.
- **Option B** suits boards with many rails or higher current. L4 signals are then referenced to a power plane; do not let them cross splits between rails, and put fast signals on L1.
- Avoid `GND / SIG / SIG / GND` unless you accept difficult rework, and avoid `SIG / SIG / GND / PWR`.

### Six layers

| Layer | Good general | Alternative |
|---|---|---|
| L1 | Signal | Signal |
| L2 | GND | GND |
| L3 | Signal (stripline) | Signal |
| L4 | Power | GND |
| L5 | GND | Power |
| L6 | Signal | Signal |

In the first option, L4/L5 form a closely spaced power-ground pair if the prepreg between them is thin. In the second, L3 is a stripline between two grounds, which suits DDR or RF routing. L6 is referenced to power, so reserve it for slow nets.

### Eight layers

| L1 | L2 | L3 | L4 | L5 | L6 | L7 | L8 |
|---|---|---|---|---|---|---|---|
| Signal | GND | Signal | PWR | GND | Signal | GND | Signal |

L3 is between GND and PWR, L6 is between two grounds, and L4/L5 are a tight power-ground pair. TI's PCIe Gen 5 evaluation board uses signal/GND/slow/PWR/PWR/slow/GND/signal, putting the fast pairs on the outer layers.

## 5. Transmission-line types

```text
 MICROSTRIP            STRIPLINE              COPLANAR WITH GROUND (CPWG)
   ====                =============           GND ==== gap ==== gap ==== GND
 ---------------        --- [===] ---          ------------------------------
 =============== GND    ============= GND      ============================== GND
 outer layer            inner layer            outer layer, ground both sides
```

| Type | Strength | Weakness |
|---|---|---|
| Microstrip | No vias needed, lower loss, easy to probe | Radiates, far-end crosstalk, solder-mask and plating variation |
| Stripline | Shielded, no far-end crosstalk, uniform | Needs vias, more dielectric loss, slower |
| CPWG | Good isolation, narrower than microstrip on thick boards, handles pads well | Needs dense ground stitching, sensitive to gap etching |

## 6. Trace widths for common impedances

> **Starting estimates only**
>
> Calculated from standard closed-form equations (Hammerstad-Jensen for microstrip, IPC formulas for stripline and coupling) with 35 µm outer copper and no solder mask. Expect ±10%. Solder mask lowers impedance by roughly 1-3 Ω. Use your fabricator's calculator for the real values.

**Outer-layer microstrip, single-ended**

| Height to plane | $\varepsilon_r$ | 50 Ω width | 40 Ω width |
|---|---|---|---|
| 0.10 mm | 4.1 | 0.18 mm (7 mil) | 0.26 mm |
| 0.20 mm | 4.4 | 0.35 mm (14 mil) | 0.52 mm |
| 0.36 mm | 4.4 | 0.66 mm (26 mil) | 0.95 mm |
| 1.0 mm (2-layer) | 4.5 | 1.8 mm | 2.6 mm |
| 1.53 mm (2-layer, 1.6 mm board) | 4.5 | 2.8 mm | 4.1 mm |

**Outer-layer differential microstrip (width at the given gap)**

| Height | Gap | 90 Ω width | 100 Ω width |
|---|---|---|---|
| 0.10 mm | 0.15 mm | 0.17 mm | 0.14 mm |
| 0.10 mm | 0.20 mm | 0.19 mm | 0.15 mm |
| 0.20 mm | 0.15 mm | 0.26 mm | 0.21 mm |
| 0.20 mm | 0.20 mm | 0.29 mm | 0.24 mm |
| 1.53 mm | 0.15 mm | ~1.1 mm | ~0.86 mm |

**Symmetric stripline (½ oz inner copper)**

| Plane-to-plane | $\varepsilon_r$ | 50 Ω width | 40 Ω width |
|---|---|---|---|
| 0.25 mm | 4.1 | 0.09 mm | 0.13 mm |
| 0.40 mm | 4.3 | 0.15 mm | 0.22 mm |
| 0.50 mm | 4.3 | 0.19 mm | 0.28 mm |

Direction of effects: wider trace → lower $Z$. Thinner dielectric → lower $Z$. Higher $\varepsilon_r$ → lower $Z$. Closer pair spacing → lower $Z_{\text{diff}}$. Thicker copper → slightly lower $Z$.

> **USB 2.0 on a two-layer board**
>
> A true 90 Ω pair on 1.6 mm two-layer FR-4 is impractically wide as microstrip. Options: use coplanar ground close on both sides (calculate it as differential CPWG), use a 0.8 mm board, or keep the run very short. At USB full speed (12 Mbit/s) impedance control matters little over a few centimetres. At high speed (480 Mbit/s) use four layers.

## 7. Differential pairs

- Signals are equal and opposite. The receiver rejects what is common to both.
- **The return current of each leg still flows mostly in the plane**, not in the other leg, at normal spacings. A pair still needs a solid reference.
- **Tight coupling** (gap ≈ width or less) saves space. **Loose coupling** (gap ≥ 2× width) uses wider, lower-loss traces and is less sensitive when the pair must separate around a via or part. Either works. What matters is that **impedance is constant along the route**.
- Match lengths **within** the pair. Skew converts differential signal to common mode, which radiates.

## 8. Materials and loss

| Material class | $\varepsilon_r$ | $D_f$ | Use |
|---|---|---|---|
| Standard FR-4 | 4.2-4.5 | 0.014-0.022 | To ~5 Gbit/s; RF to ~3 GHz when short |
| Mid-loss (GETEK, N4000-6, FR408HR) | 3.6-4.1 | ~0.009-0.012 | 5-10 Gbit/s |
| Low-loss (Megtron 6) | 3.4 | 0.002 | 16-32 Gbit/s |
| RF laminates (RO4350B, RO4835) | ~3.5 | ~0.004 | RF and microwave |
| RO3003 | 3.0 | ~0.001 | mmWave, 77 GHz radar |
| Polyimide (flex) | ~3.4 | - | Flex circuits |

Loss for one inch of differential trace (TI SNLA426):

| Material | dB at 8 GHz | dB at 16 GHz |
|---|---|---|
| Megtron 6 | 0.19 | 0.34 |
| Rogers ($D_f$ 0.0037) | 0.25 | 0.41 |
| GETEK | 0.55 | 1.02 |
| FR-4 ($D_f$ 0.014) | 0.69 | 1.29 |
| Tetra-functional FR-4 | 0.96 | 1.84 |

- **$T_g$**: use ≥150 °C for lead-free assembly, and 170 °C for thick, many-layer, or hot boards.
- **Copper roughness** adds loss above ~5 GHz. Ask for low-profile (VLP/HVLP) foil.
- **Surface finish**: ENIG is fine for general use, but its nickel layer is lossy at mmWave. TI uses immersion silver on its 77 GHz boards.
- **Fibre weave**: glass has $\varepsilon_r\approx6$ and resin $\approx3$. One leg of a pair can ride over glass while the other rides over resin, creating skew. Above ~5 Gbit/s use spread glass, rotate the design 10-35°, or route in gentle zig-zags (TI SPRAAR7J, SNLA426).
- **CTI** matters for high voltage. See the `pcb-high-voltage` skill.

## 9. Microstrip or stripline

TI's own documents disagree, because they address different problems:

| Source | Preference | Reason |
|---|---|---|
| SPRAAR7J, SNLA426 (serial links) | Outer layers | No via stubs, lower loss |
| SPRAD06C (DDR4) | Stripline | Crosstalk between many parallel lines, uniform delay |

**Decision rule:**
- A few multi-gigabit point-to-point pairs → outer layer, zero or two vias.
- Wide parallel buses → stripline.
- Emissions-critical clocks → stripline between grounds.
- Very long, very fast links → stripline on low-loss material with back-drilled vias.

## 10. Specifying impedance to the fabricator

Put this in the fabrication drawing:

```text
CONTROLLED IMPEDANCE (+/-10%), stackup per fabricator code ______
  L1  0.35 mm traces               50 ohm single-ended, ref L2
  L1  0.29 mm / 0.20 mm gap        90 ohm differential, ref L2
  L1  0.24 mm / 0.20 mm gap        100 ohm differential, ref L2
Fabricator may adjust widths by up to 10% to meet impedance.
Provide test coupon and TDR report.
```

Use a **unique width** (for example 0.351 mm) for controlled nets so that the fabricator can select them without touching other traces.
