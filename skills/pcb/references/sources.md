# Glossary and Sources

## 1. How reliable is each number

| Kind of statement | How to recognise it | Trust |
|---|---|---|
| From a document read for this skill | A document code or company is named (SPRAAR7J, ROHM, EPC...) | Good for the parts it covers. Check your own chip's guide |
| Calculated | "Computed", tables in `fundamentals.md`, `stackup.md`, and the `pcb-thermal` skill | Formula accuracy: ±10% for impedance, conservative for current |
| General engineering practice | No source named | Widely used, sensible starting point. Not checked against a document here |
| From a search summary only | Listed in section 5 as "summary" | Lower. Open the original before relying on it |

> **Priority**
>
> Your component's datasheet and your fabricator's rules beat anything in this skill. Safety distances must come from the applicable standard.

## 2. Where sources disagree

| Topic | Positions | Used here |
|---|---|---|
| Split or solid ground | SLYT166 (2000): separate. SLYT499/512, Toradex, LearnEMC: solid plane | Solid, partitioned by placement |
| Outer or inner layers for fast pairs | SPRAAR7J, SNLA426: outer. SPRAD06C: stripline for DDR | Outer for few serial pairs, inner for wide buses |
| Current per via | 0.2 A (AN-1149), 1 A (Toradex), 0.55-0.84 A (SLVA959B, 8-12 mil) | 0.5 A per 0.3 mm via |
| Ground under an inductor | ROHM: remove. TI EMI tests: keep planes | Keep L2 with shielded inductors |
| PCIe impedance | 85 Ω (add-in cards), 90 Ω (Toradex), 95-100 Ω (TI processors) | The chip's value; 85 Ω for cards |
| SATA, MIPI impedance | 100 Ω (TI), 90 Ω (Toradex) | The chip's value |
| Serpentine gap | 4W (Toradex), >5W (SPRAAR7J), ≥3W (SNLA426) | ≥4W, ≥3h minimum |
| Static bend radius, 1-2 layers | 6× (Cadence citing IPC-2223E), 10× (fabricators) | 10× |
| Dynamic bend radius | 100-200× (Cadence), 20-40× (NCAB) | ≥100× |
| Ceramic capacitor distance to edge | 5 mm (Vishay, Knowles), ~10 mm (Murata) | ≥5 mm, more if possible |
| Ceramic capacitor orientation | Parallel to break line (Murata). One blog: opposite | Parallel |
| Thermal via pitch | 1.0 mm (TI), 1.2 mm (ROHM) | 1.0-1.2 mm |
| Trace per amp (1 oz) | 1 mm (ROHM), ≥0.38 mm (AN-1149), IPC tables | IPC tables plus voltage-drop check |

## 3. Not confirmed

These points matter, and none was checked in the original document. Say so when you use one:

- **IPC-2221 spacing table** (the `pcb-high-voltage` skill): third-party transcription. Two component-lead columns (A6, A7) looked swapped and are left out.
- **Mains creepage and clearance**: 2.5/5.0 mm at 250 V RMS comes from a vendor memo, not from the IEC tables.
- **Bob Smith termination** values for Ethernet: general practice.
- **IPC-2152** comparison: from a podcast transcript with worked examples.
- **USB4, DDR5, GDDR, touch and BMS** details: general practice or summaries, not full design guides.
- **Several manufacturer documents could not be opened** (Analog Devices AN-136, MT-031, MT-101; Micron TN-40-40; Silicon Labs and Nordic antenna notes). They are listed as further reading, not as sources.

## 4. Glossary

| Term | Meaning |
|---|---|
| **AGND / DGND / PGND** | Analog, digital, power ground: names of pins or regions |
| **Annular ring** | Copper remaining around a drilled hole |
| **Anti-pad** | Clearance hole in a plane around a via |
| **Back-drilling** | Drilling out the unused part of a via barrel |
| **Balun** | Converts between balanced and unbalanced signals |
| **CAF** | Conductive anodic filament: copper growth along glass fibres |
| **Castellation** | Half plated hole at the board edge |
| **Clearance / creepage** | Distance through air / along a surface |
| **Common mode** | The part of a signal equal on both conductors |
| **Coverlay** | Protective polyimide film on flex |
| **CPWG** | Coplanar waveguide with ground beneath |
| **Crosstalk (NEXT/FEXT)** | Coupling between traces, at the near or far end |
| **CTI** | Comparative tracking index: resistance to surface tracking |
| **Decoupling** | Local supply of charge to an IC |
| **$D_f$, $\varepsilon_r$ ($D_k$)** | Loss tangent; dielectric constant |
| **Dogbone** | BGA pad joined to an adjacent via by a short trace |
| **ENIG** | Electroless nickel, immersion gold finish |
| **ESL / ESR** | Equivalent series inductance / resistance |
| **Fiducial** | Copper mark for machine vision |
| **Fly-by** | Daisy-chain topology for DDR address and clock |
| **Guard ring** | Copper at a sensitive node's potential, surrounding it |
| **HDI** | High-density interconnect: microvias, fine lines |
| **Hot loop** | Path of switched, fast-edged current in a converter |
| **Kelvin connection** | Separate sense connections that carry no load current |
| **Microstrip / stripline** | Trace above one plane / between two planes |
| **Microvia** | Laser-drilled via, usually spanning one layer |
| **NSMD / SMD pads** | Non-solder-mask-defined / solder-mask-defined |
| **ODT** | On-die termination |
| **PDN** | Power distribution network |
| **Prepreg / core** | Uncured bonding layer / cured laminate |
| **RA / ED copper** | Rolled annealed / electrodeposited foil |
| **Return current** | Current completing the loop back to its source |
| **Skew** | Difference in arrival time |
| **Stitching via** | Via joining ground copper on several layers |
| **Stub** | Unterminated branch of a net |
| **Switch node (SW)** | Node between a converter's switches and inductor |
| **TDR** | Time-domain reflectometry: measures impedance along a line |
| **Teardrop** | Widening of a trace where it joins a pad |
| **Thermal relief** | Spoked connection of a pad to a plane |
| **TVS** | Transient voltage suppressor |
| **VIPPO** | Via in pad, plated over |

## 5. Sources

**Read in full or in large part**

| Code | Document |
|---|---|
| SPRAAR7J | [TI High-Speed Interface Layout Guidelines](https://www.ti.com/lit/pdf/spraar7) |
| SCAA082A | [TI High-Speed Layout Guidelines](https://www.ti.com/lit/pdf/scaa082) |
| SNLA426 | [TI High-Speed PCB Layout for PCIe Gen 5](https://www.ti.com/lit/pdf/snla426) |
| SPRAD06C | [TI AM62x DDR Board Design and Layout](https://www.ti.com/lit/pdf/sprad06) (DDR4 section) |
| SNLA387 | [TI Ethernet PHY PCB layout checklist](https://www.ti.com/lit/pdf/snla387) |
| SNVA021 | [TI AN-1149 Layout Guidelines for Switching Power Supplies](https://www.ti.com/lit/pdf/snva021) |
| SLVA773 | [TI boost converter layout in five steps](https://www.ti.com/lit/pdf/slva773) |
| SLYT614 | [TI buck converter layout in five steps](https://www.ti.com/lit/pdf/slyt614) |
| SLYT499, SLYT512 | TI Grounding in mixed-signal systems, [part 1](https://www.ti.com/lit/pdf/slyt499), [part 2](https://www.ti.com/lit/pdf/slyt512) |
| SLVA680A | [TI ESD Protection Layout Guide](https://www.ti.com/lit/pdf/slva680) |
| SLVA959B | [TI Best Practices for Board Layout of Motor Drivers](https://www.ti.com/lit/pdf/slva959) |
| Toradex | [Layout Design Guide](https://docs.toradex.com/102492-layout-design-guide.pdf) |
| WP010 | EPC, Optimizing PCB Layout with eGaN FETs |
| 60AN066E | [ROHM PCB Layout Techniques of Buck Converter](https://fscdn.rohm.com/en/products/databook/applinote/ic/power/switching_regulator/converter_pcb_layout_appli-e.pdf) |
| 68AN100E | [ROHM PCB layout for shunt resistor sensing](https://fscdn.rohm.com/en/products/databook/applinote/common/pcb_layout_guide_for_sensing_circuits_using_shunt_resistors_an-e.pdf) |
| 65AN044E | [ROHM Heat dissipation effect of thermal vias](https://fscdn.rohm.com/en/products/databook/applinote/ic/common/heat_dissipation_effect_of_thermal_via_in_exposed_pad_type_package_an-e.pdf) |

**Read in part**

| Code | Document |
|---|---|
| SNVA638 | [TI AN-2155 Layout Tips for EMI Reduction in DC/DC Converters](https://www.ti.com/lit/pdf/snva638) |
| SNVA419C | [TI AN-2020 Thermal Design by Insight](https://www.ti.com/lit/pdf/snva419) |
| SZZA009 | [TI PCB Design Guidelines for Reduced EMI](https://www.ti.com/lit/pdf/szza009) |
| SLYT166 | [TI op-amp PCB layout](https://www.ti.com/lit/pdf/slyt166) |
| SLUA618A | [TI Fundamentals of MOSFET and IGBT Gate Driver Circuits](https://www.ti.com/lit/pdf/slua618) |
| SLUA271 | [TI QFN and SON PCB Attachment](https://www.ti.com/lit/pdf/slua271) |
| SLLA284 | [TI Digital Isolator Design Guide](https://www.ti.com/lit/pdf/slla284) |
| SLLA270 | [TI CAN Physical Layer Requirements](https://www.ti.com/lit/pdf/slla270) |
| SWRA640 | [TI CC13xx/CC26xx Hardware Configuration and PCB Design](https://www.ti.com/lit/pdf/swra640) |
| SPRACG5A | [TI mmWave Radar RF PCB Design](https://www.ti.com/lit/pdf/spracg5) |
| AN2867 | ST Oscillator design guide for STM8/STM32 (layout section) |
| AN91445 | Infineon Antenna Design and RF Layout Guidelines |
| - | [J. Coonrod, PCB Concerns for Millimeter-Wave Circuits](https://rogerscorp.com/-/media/project/rogerscorp/documents/articles/english/advanced-connectivity-solutions/pcb-design-and-fabrication-concerns-for-millimeter-wave-circuits.pdf) |
| - | [T. Hausherr, Solving the Metric Pitch BGA Dilemma](https://www.electronics.org/system/files/technical_resource/E14%26S03-04.pdf) |
| - | [Vishay, Board Flexure Damage to MLCCs](https://www.vishay.com/docs/49088/49088_technicalpaper.pdf) |
| - | Cadence Rigid-Flex checklist |

**Web pages**

- Altium: [decoupling capacitor location](https://resources.altium.com/p/when-does-decoupling-capacitor-location-matter-pcb), [spreading inductance](https://resources.altium.com/p/what-spreading-inductance), [IPC-2221 vs 2152](https://resources.altium.com/p/ipc-2221-vs-2152-truth-about-pcb-trace-current-ratings), [ground planes](https://resources.altium.com/p/pcb-ground-plane-best-practices-your-multilayer-stackup)
- Murata: [MLCC layout against cracking](https://article.murata.com/en-eu/article/layout-helps-prevent-chip-mlcc-from-cracking)
- TI: [guarding and shielding, SBOU282A](https://www.ti.com/document-viewer/lit/html/SBOU282A/GUID-38E3295F-9824-4AD6-B63E-E7886DB3E6A0)
- Espressif ESP32-S3 PCB layout guidelines
- Capability pages of JLCPCB, OSH Park, PCBWay, Eurocircuits

**Search summaries only (originals not opened)**

- LearnEMC: [worst EMC guidelines](https://learnemc.com/some-of-the-worst-emc-design-guidelines), [EMC design myths](https://www.learnemc.com/emc-design-myths)
- Intel: [crosstalk minimisation, AN 958](https://www.intel.com/content/www/us/en/docs/programmable/683073/current/cross-talk-minimization.html)
- Power Integrations: [spacing memo](https://www.power.com/sites/default/files/knowledgebase/files/Apps%20Memo%20-%20ESD%20Spark%20gap%20spacing%20-%20Rev%20B.pdf)
- TI: [bq20z40 battery gauge layout, SLUA534](https://ti.com/lit/pdf/slua534); RS-485 transceiver datasheets; touch checklist SLAU857A
- Microchip: [touch sensor design guide](https://developerhelp.microchip.com/xwiki/bin/view/applications/touch-gesture/start-qtouch-capacitive-sensing-library/design-guides/surface-sensor-design-guide/), leakage-current page
- Sierra Circuits (test point spacing, flex), Epec, NCAB, and JLCPCB (flex), Cadence (fiducials)

## 6. Further reading

General recommendations, not used as sources:

- H. Johnson and M. Graham, *High-Speed Digital Design*
- E. Bogatin, *Signal and Power Integrity - Simplified*
- H. Ott, *Electromagnetic Compatibility Engineering*
- L. Ritchey, *Right the First Time*
- Standards: IPC-2221/2222 (design), IPC-2223 (flex), IPC-2152 (current), IPC-7351 (land patterns), IPC-6012/6013 (acceptance), IPC-A-610 (assembly), IEC 62368-1 (safety)
- Analog Devices tutorials MT-031, MT-101 and AN-136
