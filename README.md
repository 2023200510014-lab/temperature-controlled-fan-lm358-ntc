# Temperature Controlled Fan

An automatic cooling fan controller built without a microcontroller using an LM358 comparator, an NTC thermistor, and a BD135 transistor.

## How It Works
A 10 kΩ NTC thermistor voltage divider feeds temperature-dependent voltage to the LM358 non-inverting input (Pin 3), while a 10 kΩ preset sets the reference voltage at Pin 2. When heat increases and Pin 3 crosses the reference level, the LM358 output goes HIGH and switches ON the BD135 transistor to run the 12V fan.

## What Was Used
- LM358 IC
- 10 kΩ NTC thermistor & 10 kΩ preset
- BD135 NPN transistor
- Resistors (1 kΩ, 10 kΩ), breadboard, jumper wires, and 12V fan/supply

## File
- `Temperature_Controlled_Fan_Report.pdf` — Project report with circuit and hardware details.
