---
name: pcb-high-speed
description: >-
  PCB layout for fast digital signals. Use for USB, USB-C, Ethernet, RGMII,
  PCIe, SATA, HDMI, DisplayPort, MIPI, LVDS, SD, eMMC, QSPI, SPI, I2C, CAN,
  RS-485, DDR3, DDR4, or LPDDR routing; differential pairs, length matching,
  skew, serpentines, via stubs, or signal integrity problems.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# High-speed digital layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Unbroken ground reference from pin to pin** outranks every other rule. If a
   pair must change reference planes, put ground vias beside the signal vias.
2. **The controller's own layout guide wins.** Vendors specify different
   impedances for the same interface.
3. **Match within a pair tightly, at the point of the mismatch.** Match between
   pairs only as the interface needs. Embedded-clock links such as PCIe need
   almost none.
4. **No stubs and no test pads** on fast pairs.
5. **Check polarity before swapping.** PCIe and USB SuperSpeed allow it. USB 2.0
   D+/D- does not.
6. **Compute trace width for the real stackup.** Do not reuse a width from
   another board.
7. **DDR address and clock use fly-by** with termination after the last device.
   Each data byte is matched to its own strobe, not to other bytes.

## Where to look

| Task | Read |
| --- | --- |
| General pair routing, vias, stubs, coupling capacitors, clocks, loss budget | `references/signal-integrity.md` |
| Limits and pin-level rules for one named interface | `references/interfaces.md` |
| DDR3, DDR4, LPDDR, SDRAM, or HyperBus | `references/ddr.md` |

References end with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| Traces need a width, or the stackup is undecided | `pcb` |
| The controller or memory is a BGA | `pcb-bga` |
| The interface leaves the board through a connector | `pcb-emc` |
| A bus must cross an isolation barrier | `pcb-high-voltage` |

Skill names may carry a prefix, such as `agentic-skills:pcb-high-speed`.
