---
title: Power Budget
---

## Overview
My power budget estimates the total current required for my heart rate monitor PCB, including the PIC18F57Q43 Curiosity Nano board, the MCP6004 op-amp, the thermistor circuit, and the red LED. The current consumption is approximately 104.25 mA based on the current estimates, but this is a preliminary total because the blue LED and any external loads have not yet been included. It also helps verify that the 9V input and L7805 voltage regulator can provide the required 5V power while accounting for the regulator’s heat dissipation.

![budget1](PB1.png)
![budget1](PB2.png)

## Power Budget Analysis

### How the power budget was used

I used the power budget spreadsheet to estimate how much current my PCB needs and to check that the power chain (9 V adapter, input fuse, and 5 V regulator) can supply it. The steps were:

1. **Listed every load on the 5 V rail** and assigned each a current. The Curiosity Nano (PIC18F57Q43 plus onboard debugger) was given a 100 mA planning allocation, and the MCP6004 op amp a 1 mA allowance. The thermistor divider was calculated as 5 V ÷ (10 kΩ + 10 kΩ) = 0.25 mA, and the red LED as (5 V − 2 V) ÷ 1 kΩ ≈ 3 mA, assuming about 2 V forward voltage.
2. **Summed the loads** to get a partial planning total of **104.25 mA**.
3. **Applied a 25% safety margin**, giving a required rail current of about **130.3 mA**.
4. **Compared that against the 5 V regulator's 200 mA design target**, which leaves about **69.7 mA** of remaining margin.
5. **Checked the upstream supply.** The Pololu 1470 adapter is rated for 9 V at 1 A (9 W maximum), and the 800 mA input fuse is the tighter limit. After the 200 mA regulator allocation, about **600 mA** of fuse-limited headroom remains on the 9 V input.
6. **Estimated regulator heat and temperature.** The L7805 is a linear regulator, so it dissipates (9 V − 5 V) × I as heat. Using the datasheet's junction-to-ambient thermal resistance of about 50 °C/W for the TO-220 package and a 25 °C ambient, the junction temperature is T = 25 °C + (P × 50 °C/W):

| Load current | Regulator heat | Temperature rise | Junction temperature (25 °C ambient) |
|---|---|---|---|
| 100 mA | 0.4 W | 20 °C | about 45 °C |
| 130.3 mA (margin-adjusted load) | 0.52 W | about 26 °C | about 51 °C |
| 200 mA (design target) | 0.8 W | 40 °C | about 65 °C |

### Conclusions

- **The power chain is adequate.** The adapter, fuse and regulator all have room above my estimated load. Even at the full 200 mA target, the design stays well under the 800 mA fuse and the adapter's 1 A rating.
- **The Curiosity Nano dominates the budget.** It makes up about 96% of the partial total, so the result depends mostly on that provisional allocation. Everything else on the rail adds only about 4 mA.
- **No heatsink is needed.** Even at the full 200 mA target, the estimated junction temperature is about 65 °C at 25 °C ambient, and about 80 °C at 40 °C ambient. Both are well below the regulator's 125 °C maximum junction temperature. The regulator will run warm, though, so I will keep it clear of the thermistor and other temperature-sensitive parts. My thermistor subsystem lets me monitor board temperature during testing.
- **The total is a partial estimate.** The blue LED and external header loads are marked TBD and are excluded from the totals. The blue LED has no series current-limiting resistor in the current schematic, so its current can't be calculated until a resistor is chosen. As a worst case, a typical 5 mm indicator LED is limited to about 20 mA, and adding 20 mA (25 mA with the safety margin) would raise the rail to about 155 mA, still under the 200 mA target. External peripherals would add current if any are connected.
- **The estimates are planning values, not measurements.** The Nano, MCP6004 and regulator figures are allocations or targets rather than measured currents. [Add your measured current from a bench supply or multimeter, if you have tested, and note any difference from the estimate.]

## Resouces

The power budget is available as a PDF download [*here*](PCBPowerBudget.pdf) and as a Microsoft Excel Sheet [*here*](PCBPowerBudget.xlsx).
