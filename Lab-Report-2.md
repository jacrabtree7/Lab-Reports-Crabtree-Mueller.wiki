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
Step 1: First, we used the DMM to ensure the resistance values of all our given resistors were within tolerance. All our resistors were within tolerance so none had to be replaced.

Step 2: Once resistor values were verified, the soldering iron was used to construct the circuit shown in schematic 1. This included soldering three resistors in series, while also soldering a power and ground cable to the PCB for the DC Power Supply to connect to. The soldering can be seen in Image 1.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic1.png)
Schematic 1

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/Image2.jpeg)
Image 1

Step 3: Next we used the DMM to measure the voltage drop across each resistor in the circuit shown in schematic 1. This was done by connecting the DC power supply to the soldered ground and power cables, setting the Power Supply to 10 V DC, and then placing the leads of the DMM in parallel with each resistor to measure the voltage drop. Results for this step are found in Table 1.

Step 4: Next, we used the DMM to measure the current in the circuit seen in Schematic 1. This was done by placing the DMM in series with the circuit, meaning the positive lead was placed on the end of resistor 3 and the negative lead was placed on the ground lead of the power supply.

Step 5: Next, we built the circuit shown in Schematic 2 on the prototyping breadboard using the given resistors and wires. the build circuit is seen in Image 2

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic2.png)
Schematic 2

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/image5.jpeg)
Image 2

Step 6: After that, we measured the voltage drop across R5 and current through R5. Before measuring, the output of the DC Power Supply was verified using the DMM (Value measured at 10.02 V). The voltage drop was found by placing the DMM in parallel with the resistor and recording the voltage shown. The current was found by placing the DMM in series with the resistor and recording the current shown. The results for this step are found in Table 2.

Step 7: Next, R5 was removed from the circuit we build on the breadboard making our circuit match the schematic shown below.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic3.png)
Schematic 3

Step 8: Then, current was measured in series with each resistor still present in the circuit using the DMM. We also checked these measurements by calculating the expected current using the resistances and previously measured voltage drops. Results for this step are found in Table 3.

Step 9: Next, with R5 still removed we measured the voltage drop across all present resistors using the DMM in parallel. We also calculated the voltages using Ohm's Law. The results for this step are shown in Table 4.

Step 10: Lastly, the Thevenin and Norton values for the circuit in Schematic 3 were calculated. These results are shown in Table 5.

## Test Results
**Part 1, Table 1**

Schematic 1 Current Values
| Current Label | Measured Value |
| ------------- | ------------- |
| I1 | 1.8 mA |
| I2/I3 | 0.15 mA |
| I4 | 0 mA |
| I5/IL | 1.64 mA |
Add analysis

**Part 2, Table 2**

Resistors Voltage Drop
| Voltage | Measured Magnitude| Calculated Voltages |
| ------------- | ------------- | ------------- |
| V1 | 8. 43 V | 4700 ohms * 1.8 mA = 8.46 V |
| V2 | 1.08 V | 6800 ohms * 0.15 mA = 1.02 V |
| V3 | 2.42 V | 15000 ohms * 0 mA = 0 V |
| V4 | 3. 49 V | 2200 ohms * 1.64 mA = 3.608 V | 


**Part 2, Table 3**

Thevenin and Norton Values
| | Measured | Calculated |
| ------------- | ------------- | ------------- |
| VTH | 9.69 V | x |
| IN | 2.55 mA | x |
| RTH | 3820 ohms | x |

## Discussion

Discussion Question 1: 
Power Dissipated by resistors
|  | Power Dissipated, W | 
| ------------- | ------------- |
| R1 | (0.51^2)*4700 = 0.00122 |
| R2 | (0.46^2)*6800 = 0.0014389 |
| R3 | (0.46^2)*15000 = 0.003174 |
| R4 | (0.06^2)*220000 = 0.000792 |

Discussion Question 2: 
Discussion Question 3: 
Discussion Question 4: 

## Conclusion

To conclude, through the measurement of various components within series and parallel circuits, we were able to grasp the importance of Kirchhoff's Voltage and Current Laws, as well as Thevenin's theorem. Our study of Thevenin’s Theorem demonstrated how a circuit with many components can be replaced with an equivalent single voltage source and resistor model, while Kirchhoff's laws allowed us to study a small portion of the circuit. Overall, this lab reinforced the possible applications of KVL, KCL, and Thevenin’s Theorem in circuit analysis. KVL and KCL provide the foundation for understanding circuit behavior, while Thevenin’s Theorem offers a powerful tool for circuit simplification. Future work could explore additional circuit configurations, including those with dependent sources or AC circuits, to further expand on these concepts.