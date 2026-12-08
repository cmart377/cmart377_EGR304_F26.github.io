## Version 2.0: Proposed Hardware Improvements

Version 1.0 of my PCB meets its core job: it powers itself from a 9 V adapter, reads the analog heart rate signal from Connector 1, converts it to digital, and passes it to Connectors 2 and 3 while monitoring its own temperature. Working through the power budget and schematic (Figure [X]) showed several places where a second revision would be safer, more efficient, and easier to test. The improvements below are ordered by how much they would matter.

### 1. Add a current-limiting resistor to the blue LED

The schematic shows the blue power-indicator LED on the 5 V rail without a series resistor, unlike the red LED, which has a 1 kω resistor. Without one, the LED's current is determined solely by the supply and the LED itself, so it could draw far more than intended or fail prematurely. This is also why the blue LED is marked "TBD" in my power budget: its current can't be calculated from the design. Adding a resistor (for example, 1 kω, yielding roughly 2 mA at 5 V) would make the current predictable, protect the part, and let me complete the budget rather than leaving it as a partial estimate.

### 2. Replace the linear regulator with a switching regulator

The L7805 steps 9 V down to 5 V by burning the difference as heat. At my margin-adjusted load of about 130 mA, that is roughly 0.52 W of heat, and the regulator is only about 56% efficient (5 V ÷ 9 V). Of the 1.17 W drawn from the adapter, more than 40% is wasted. The temperature estimate is still safe (about 51 °C at 25 °C ambient), but that heat sits on the same board as my thermistor, which can make the "HOT" reading partly about the regulator rather than the environment. A small buck converter would deliver the same 5 V at about 85–90% efficiency, reduce heat severalfold, and leave more fuse and adapter headroom. The trade-off is added cost, switching noise near an analog input, and a more careful layout.

### 3. Replace the Curiosity Nano with a bare microcontroller

My power budget shows the Curiosity Nano accounting for about 96% of the partial rail total (100 mA of 104.25 mA), and it is also the most expensive part at $10.61. Much of that is the evaluation board's debugger circuitry, which my final product doesn't need. Placing the PIC18F57Q43 directly on the PCB with a small programming header would reduce current draw, cost, and board size. It would also replace my provisional 100 mA allocation with a figure taken from the microcontroller's datasheet and measured on the bench, making the whole budget more trustworthy.

### 4. Improve input protection

The schematic has an input fuse, but the component list lists it as rated for 250 VAC, and the BOM doesn't specify a DC rating, which is what this circuit actually uses. Version 2.0 should use a fuse with a confirmed DC rating. It should also add reverse-polarity protection (a series diode or a P-channel MOSFET) so a wrong adapter can't damage the regulator and microcontroller, and a transient-voltage suppressor on the 9 V input. These parts cost cents, and without them one wiring mistake could destroy the board.

### 5. Condition and protect the analog input

Connector 1 brings an external analog heart rate signal directly toward the microcontroller's ADC pin (RA5). Version 2.0 should add an RC low-pass filter to reduce noise and aliasing before the ADC, and a series resistor with clamp diodes to protect the pin from voltages outside 0–5 V. Because the signal comes from a teammate's subsystem, a miswire or an unexpected output could otherwise damage my input.

### 6. Improve the temperature subsystem

The thermistor and op amp currently report "HOT" or "GOOD." Version 2.0 should place the thermistor deliberately near the hottest part of the board (the regulator or its replacement), add test points on the divider and op-amp outputs, and make the threshold easy to adjust in hardware or firmware. A second reading point away from the regulator would help separate board self-heating from ambient temperature.

### 7. Simplify the spare connections and add test points

I included spare analog and digital connections in case a primary line fails, but only one analog line and one digital line are needed at each of Connectors 2 and 3. Unused lines add routing, cost, and room for error. Version 2.0 should keep a smaller, clearly labeled set of spares, tie unused pins to a defined state, and add test points and silkscreen labels for power, ground and each signal so debugging doesn't require probing tiny pads.

### 8. Use keyed, locking connectors

Connectors 1, 2, and 3 join my board to three different teammates' subsystems. Keyed or locking connectors would prevent reversed or misaligned cables, which are a likely cause of failure when several people connect and disconnect boards.

### Summary

Version 1.0 proves the design works, but Version 2.0 would make it safer (LED resistor, input protection, input conditioning), more efficient (switching regulator, bare microcontroller), and easier to verify (test points, labeled connectors, a better-placed thermistor). Each change is backed by something the power budget or schematic already shows, so the revised design would be more robust, cheaper, and cooler-running.
