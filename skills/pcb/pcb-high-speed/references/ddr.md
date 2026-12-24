# DDR Memory

> **Summary**
>
> - **Copy the processor vendor's reference layout** if you possibly can. Same stackup, same part placement.
> - Split the nets into **byte lanes** (DQ, DM, DQS) and **address/command/clock**. Match inside each group, not between them.
> - DDR3/DDR4 address and clock use **fly-by** routing with termination at the far end. Data is point-to-point.
> - All over **unbroken ground**. Use ≥6 layers.
> - Do your timing in picoseconds, including vias and package delay.

## 1. The signal groups

| Group | Nets | Referenced to | Topology |
|---|---|---|---|
| Byte lane (one per 8 bits) | DQ0-7, DM/DBI, DQS_P/N | Its own **DQS** | Point-to-point |
| Address / command / control | A, BA, BG, ACT, CS, CKE, ODT, RAS/CAS/WE | **CK** | Fly-by |
| Clock | CK_P/N | - | Fly-by |
| Static | RESET, ALERT, ZQ, VREF | - | Any |

A 32-bit interface therefore has four independent byte-lane problems plus one address problem.

## 2. Topologies

```text
 FLY-BY (DDR3, DDR4)                            BALANCED T (older DDR2, some LPDDR)
 CPU ----+-------+-------+-------+---[Rtt]-VTT            CPU ----+----+--- DRAM
         |       |       |       |                                |    +--- DRAM
       DRAM    DRAM    DRAM    DRAM                               +----+--- DRAM
                                                                       +--- DRAM
```

In fly-by, the clock reaches each DRAM at a different time. The controller's **write leveling** compensates per byte lane. So byte lanes do not need to match one another. TI's DDR4 guide requires fly-by and **rules out** balanced T.

## 3. Layers and impedance

From TI SPRAD06C (AM62x, DDR4 up to 1600 MT/s). Other controllers differ:

- ≥6 layers; ≥10 on dense boards.
- 40 Ω single-ended, 80 Ω differential, ±10%. (Many other vendors specify 50/100 Ω or 40/80 Ω.)
- Stripline preferred.
- Data and clock reference **VSS** (ground). Address may reference VSS or VDDQ.
- No plane cuts beneath any DDR net.
- Adjacent signal layers only if orthogonal and spaced >3× the distance to their planes.

## 4. Placement

- DRAMs close to the controller: ~10-25 mm, enough for the escape and matching.
- Rotate so that data balls face the controller's data balls.
- Define a **DDR keep-out region** covering the controller, DRAMs and terminators. No other signals inside it on any DDR layer, and the plane is unbroken.
- Reserve space for terminators beyond the last DRAM.
- For clamshell (DRAMs on both sides), watch mirrored pinouts, and follow a vendor example.

## 5. Matching rules

TI AM62x DDR4 limits, in picoseconds:

| Requirement | Limit |
|---|---|
| CK_P to CK_N, per segment / total | 0.4 / 0.8 ps |
| Address/command to CK, per segment / total | 3 / 4 ps |
| Address and CK total length | ≤500 ps |
| Address stubs at each DRAM | ≤17 ps |
| Address vias | ≤3 |
| DQ/DM to DQS in the same byte | ≤2 ps |
| DQS_P to DQS_N | 0.4 ps |
| Data length | ≤500 ps |
| Data vias | ≤2, equal count within a byte |
| Byte to byte | No matching needed |

1 ps ≈ 5 mil ≈ 0.13 mm in TI's guide (0.15 mm by calculation for stripline). The limits are tight, but the CAD tool makes them routine.

How to do it well:
1. Route everything as directly as possible.
2. Find the **longest** net in each byte. Lengthen the others to suit. Never shorten the DQS by moving it to another layer.
3. Keep **all nets of one byte on the same layer** with the same via count. Then via delay cancels.
4. If groups must mix layers, compare delay, not length. TI divides microstrip length by 1.1.
5. Include **package delay** if the vendor publishes it, and set it on each pin in the CAD tool. If the vendor's rules already account for it, do not add it twice.

## 6. Spacing

| Between | Spacing |
|---|---|
| Nets in the same byte | 3W (centre to centre) |
| Different groups (byte to byte, data to address) | 4W |
| DQS or CK to anything else | 4W or more |
| Near the BGAs | 2W allowed, for ≤500 mil (12.7 mm) |

Serpentine gaps: same rules as other nets, ≥3W. Tight meanders cause errors that the length report does not show.

## 7. Swapping

| Swap | Allowed? |
|---|---|
| DQ bits within a byte | Yes, normally. Not when write CRC is used on DDR4 |
| Whole byte lanes | Yes, if the lane moves with its DQS and DM, and the controller allows it |
| Address / command | **No** (except the defined mirroring on clamshell designs) |
| DQS_P / DQS_N | No |

Check the controller's manual: some reserve one DQ bit per byte (often bit 0) for write leveling. LPDDR4 has its own rules, because CA training uses DQ bits.

Swapping bits untangles almost any byte lane. Do it before you start meandering.

## 8. Termination and VTT

- Data: on-die termination (ODT), no board resistors.
- Address/command: ~40-50 Ω from the **end** of the fly-by line to VTT (half of VDDQ).
- VTT is a **local copper island** near the terminators, wide, with ~1 µF per two resistors, plus bulk. The VTT regulator sits next to it.
- CK is terminated at the far end: a resistor on each leg to a common capacitor connected to VDDQ, or ~80-100 Ω across, as the guide says.
- For a **single** DRAM with short traces, VTT can sometimes be omitted (TI allows it), but CK termination is always required.

## 9. VREF and ZQ

- VREFCA: ~20 mil wide, 0.1 µF at every device, spaced well away from switching nets.
- ZQ: 240 Ω 1% to ground, right at the ball, one for **each** device and one for the controller. Never shared.

## 10. Power

- VDDQ plane or wide pour below the controller and DRAMs, adjacent to ground.
- Decoupling: many small capacitors (0201-0402) beneath or next to the packages, ≤150 mil from the balls, ≥2 vias each.
- VPP (2.5 V for DDR4): its own capacitors at each device.
- One ground via per ground ball where space allows.

## 11. Routing order

1. Place parts, assign byte lanes to layers.
2. Fan out the BGAs.
3. DQS pairs and CK pair.
4. DQ and DM by byte.
5. Address/command fly-by chain.
6. Terminators, VTT, VREF.
7. Tune lengths: DQS, then DQ, then CK, then address.
8. Check planes.

## 12. Other memory types

| Type | Differences |
|---|---|
| **DDR3 / DDR3L** | As DDR4, with looser limits. VREFDQ needed externally. T-topology is sometimes permitted at low speed |
| **LPDDR4 / 4X** | Point-to-point to one package, two 16-bit channels, ODT on CA, no VTT. Tight: often HDI. Follow the SoC guide exactly |
| **DDR5** | Each DIMM has two sub-channels; on-die ECC; DFE receivers; CA is terminated on die; power management on the module. Simulation expected |
| **GDDR6, HBM** | Specialist designs, with simulation throughout and vendor cooperation |
| **SDRAM (SDR, 100-166 MHz)** | 50 Ω, series 22-33 Ω at the driver, <50-75 mm. Match within ~10 mm. Works on four layers |
| **PSRAM / HyperBus / OSPI** | 50 Ω, <50 mm, match data to the strobe within ~2-5 mm |

> **Avoid the problem**
>
> Consider a system-on-module (SoM), or an MCU/SoC with memory in the package. For one-off projects this saves the most risk.

## 13. Checklist

- [ ] Controller vendor's guide read; its numbers entered as constraints
- [ ] DDR region has an unbroken ground plane
- [ ] Every byte lane on one layer with equal vias
- [ ] DQS and CK pairs matched per segment
- [ ] Address chain passes DRAMs in the same order for every net
- [ ] Terminators *after* the last DRAM
- [ ] ZQ resistor for each device
- [ ] VREF decoupled at every device
- [ ] Bit swaps checked against the controller manual and written into the schematic
- [ ] Simulated, if above ~1600-2400 MT/s or deviating from the guide
