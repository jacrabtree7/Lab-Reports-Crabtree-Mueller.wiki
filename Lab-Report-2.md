# Labratory Report for Lab 2 of BAE305 Spring 2025
## Lab 2: For Good Measure: Basic Circuits
- 1/29/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
The purpose of this lab is to explore and understand various electrical laws. These include Kirchhoff's Voltage Law, Kirchhoff's Current Law, and Ohm's Law. To help us understand these laws, multiple circuits were constructed, both on breadboards and PCB, and used to measure various values, which we could then use to verify the aforementioned electrical laws. Also, we explored Thevenin's and Superposition theorem, which allow circuits to be simplified, making them easier to measure.  Overall, we leaned that Ohm's, Kirchhoff's and Thevenin's theorems and laws are all very useful and important for circuit analysis.
## Materials and Equipment
- 8 resistors
- RoHS Certified Solder 
- Fluke Digital Multimeter (DMM)
- DC Power Supply
- Soldering Iron
## Methods
Step 1: First, we used the DMM to ensure the resistance values of all our given resistors. All our resistors were within tolerance so none had to be replaced.

Insert Image of measuring resistance

Step 2: Once resistor values were verified, the soldering iron was used to construct the circuit shown in schematic 1. This included soldering three resistors in series, while also soldering a power and ground cable to the PCB for the DC Power Supply to connect to.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic1.png)

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/Image2.jpeg)

Step 3: Next we used the DMM to measure the voltage drop across each resistor in the circuit shown in schematic 1. This was done by connecting the DC power supply to the soldered ground and power cables, setting the Power Supply to 10 V DC, and then placing the leads of the DMM in parallel with each resistor to measure the voltage drop. Results for this step are found in Table 1.

Insert Image 3

Step 4: Next, we used the DMM to measure the current in the circuit seen in Schematic 1. This was done by placing the DMM in series with the circuit, meaning the positive lead was placed on the end of resistor 3 and the negative lead was placed on the ground lead of the power supply.

Insert Image 4

Step 5: Next, we built the circuit shown in Schematic 2 on the prototyping breadboard using the given resistors and wires.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic2.png)

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/image5.jpeg)

Step 6: After that, measured the voltage drop across and current through R5. Before measuring, the output of the DC Power Supply was verified using the DMM (Value measured at 10.02 V). The voltage drop was found by placing the DMM in parallel with the resistor and recording the voltage shown. The current was found by placing the DMM in series with the resistor and recording the current shown. The results for this step are found in Table 2.

Insert Image 6

Step 7: Next, R5 was removed from the circuit we build on the breadboard making our circuit match the schematic shown below.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic3.png)

Step 8: Then, current was measured in series with each resistor still present in the circuit using the DMM in series with the desired resistor. We also checked these measurements by calculating the expected using the resistances and previously measured voltage drops. Results for this step are found in Table 3.

Step 9: Next, with R5 still removed the voltage drop across all resistors present in the circuit shown in Schematic 3 were measured using the DMM in parallel. The results for this step are shown in Table 4.

## Test Results
**Table 1**

Schematic 1 Circuits Voltage Drops
| Resistor Value (ohms) | Voltage Drop (V) |
| ------------- | ------------- |
| 1000 | 1.215 |
| 2200 | 2.67 |
| 5100 | 6.123 |

**Table 2**

Resistor 5 Current and Voltage Drop
|  | Measured | 
| ------------- | ------------- |
| VL | 3.515 V |
| CL | 1.64 mA |

Our instruments did agree with the expected values except for our last capacitor since the actual value was below the minimum capacitance measurement for the Fluke DMM. The capacitor we were given had an expected value of 22 pico-Farads and the minimum measurement was 300 pico-Farads. Polarity does matter for electrolytic capacitors so we had to ensure our leads were on the corrects legs of the capacitor by placing the positive lead on the longer leg (anode). Also, due to the construction of breadboards and capacitors we had to measure outside of the breadboard or the capacitor would then be in parallel.

**Table 3**

Current Through Resistors
| Current  | Measured Currents | Calculated Currents |
| ------------- | ------------- | ------------- |
| I1(IR1) | 0.51 mA | 2.33V/4700 ohms = 0.50 mA |
| I2(IR2) | 0.46 mA | 3.05V/6800 ohms = 0.45 mA |
| I3(IR3) | 0.06 mA | 9.67V/220000 ohms = 0.04 mA |

**Table 4**

Resistor Voltage Drops
| Voltage | Measured Magnitude | Calculated Voltages|
| ------------- | ------------- | ------------- |
| V1 | 2.33 V| 0.51 mA * 4700 ohms = 2.397 V |
| V2 | 3.05 V| 0.46 mA * 6800 ohms = 3.128 V |
| V3 | 6.63 V | 0.46 mA * 15000 ohms = 6.9 V |
| V4 = V5 | 9.67 V | 0.06 mA * 220000 ohms = 12.9 V |

## Discussion

Discussion Question 1: 

Discussion Question 2: y the table.

## Conclusion

Overall, 