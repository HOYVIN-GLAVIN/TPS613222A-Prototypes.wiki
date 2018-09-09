# TPS613222A
This repository details some of the information I have gathered through experimenting with the TPS613222A from Texas Instruments. I'm using the IC to boost the voltage of a LiPo or alkaline battery to 5V to run Arduino microcontrollers in my various home projects.

# Bill of Materials

I ordered the majority of the components for this board from element14.com. I have noted the order code in brackets instead of hyperlinks. Pasting the order code into search box should take you straight to the order page.

1x TPS613222A (2894172)
1x 1N5821 Schottky Diode (2535564)
1x 5 Ohm 1W Resistor (1879004)
1x 120pF Ceramic Capacitor (1694190)
1x 4.7uH Inductor (2062669)
2x 10uF Electrolytic Capacitor (1834168)

I wasn't too concerned about component selection for the development board, so you should be able to select more appropriate components.

# Files
Refer to the code section of this repository for the EAGLE library (SOT-23-5 package). Follow the schematic for 5V operation shown in the datasheet.

# Construction Notes
* Pins on the SOT-23-5 can be difficult to solder. However, soldering NC pins by mistake to another pin (in my case, NC pin 3 to GND pin 2) seems to not effect the operation
* The 1N5821 lead diameter is 1.5mm


