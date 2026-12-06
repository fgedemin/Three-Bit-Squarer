# 3:6 Binary Squarer
A combinational digital logic circuit that takes a 3-bit binary input (0 - 7) via DIP switches and outputs its 6-bit binary square (0 - 49) on LEDs using discrete TTL logic ICs.

![3:6 Squarer Prototype](assets/396102062_6731103763622648_1917167926737716089_n.png)

## Truth Table
|Decimal|Input (`x y z`)|Square|Output (`s5 s4 s3 s2 s1 s0)|
|:---:|:---:|:---:|:---:|
|`0`|`0 0 0`|`0`|`0 0 0 0 0 0`|
|`1`|`0 0 1`|`1`|`0 0 0 0 0 1`|
|`2`|`0 1 0`|`4`|`0 0 0 1 0 0`|
|`3`|`0 1 1`|`9`|`0 0 1 0 0 1`|
|`4`|`1 0 0`|`16`|`0 1 0 0 0 0`|
|`5`|`1 0 1`|`25`|`0 1 1 0 0 1`|
|`6`|`1 1 0`|`36`|`1 0 0 1 0 0`|
|`7`|`1 1 1`|`49`|`1 1 0 0 0 1`|

## Boolean Equations
Simplified via Karnaugh Maps (K-Map) from the truth table above:
- `s5` = `x · y`
- `s4` = `x · (y' + z)`
- `s3` = `z · (x'y + xy')`
- `s2` = `y · z'`
- `s1` = `0`
- `s0` = `z`
## Materials
|Component|Qty|
|---|:---:|
|800-pin Solderless Breadboard|2|
|`SN74LS04N` Hex inverter (NOT Gate)|1|
|`SN74LS08N` Quad 2-input AND Gate|1|
|`SN74LS32N` Quad 2-input OR Gate|1|
|4-bit DIP switch|1|
|5mm Blue LED (Input Indicators)|3|
|5mm Red LED (Output Indicators)|6|
|1kΩ 1/4W Resistor|43|
|Solid Core Wires|6m|
|5v power supply|1|

## Circuit Diagram

![logisim circuit diagram](assets/Screenshot 2026-12-07 042648.png)

## Hardware Troubleshooting Notes
- Early tests with a 3V battery underpowered the ICs, and a 9V battery caused erratic behavior; switching to a regulated 5V power supply stabilized logic levels
- Out of 15 ICs tested during assembly, only 3 functioned properly and were used in the final build
- Adding 1kΩ resistors accross the IC input and output pins elimited floating inputs and output LED lag

## Scopes and Limitations
### Scopes
- The circuit computes the exact 6-bit binary square of any unsigned 3-bit integer input (`0` to `7`) using combinational circuits
- Displays both the active 3-bit input and the resulting 6-bit binary output directly via LEDs
### Limitations
- Input values are strictly limited to 3-bit unsigned integers
- Output is displayed in raw 6-bit binary LEDs rather than decimal seven-segment displays
- Prototype is built on solderless breadboards and requires a regulated 5V DC supply

## Documentation and Files
- [Project Documentation](assets/coe128b_b2_project.pdf) - full course documentation with K-map derivations, BOM, and simulation outputs
- [Logicly Interactive](assets/3bitsquarer.logicly) - Interactive Logic.ly circuit schematic
