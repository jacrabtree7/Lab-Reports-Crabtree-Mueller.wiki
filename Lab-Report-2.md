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

Step 4: Next, we used the DMM to measure the current in the circuit seen in Schematic 1. This was done by placing the DMM in series with the circuit, meaning the positive lead was placed on the end of resistor 3 and the negative lead was placed on the ground lead of the power supply. These values can be found in Table 2.

Step 5: Next, we built the circuit shown in Schematic 2 on the breadboard using the given resistors and wires. The built circuit is seen in Image 2

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic2.png)
Schematic 2

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/image5.jpeg)
Image 2

Step 6: Next, R5 was removed from the circuit we build on the breadboard making our circuit match the schematic shown below.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%202%20Photos/schematic3.png)
Schematic 3

Step 7: Then, we used the DMM to measure the voltage across R4. This value is found in Table 3.

Step 8: Next, with R5 still removed we connected the leads of the DMM to the terminals of R4 in order to measure IN, the value of which is found in Table 3.

Step 9: Lastly, the DC Power supply was disconnected and a wire was used to join the disconnected end of R1 with the disconnected end of r3. With this setup, we then used the DMM to measure the equivalent resistance or RTH for the entire circuit. This value is found in Table 3.

## Test Results
**Part 1, Table 1**

Schematic 1 Current Values
| Current Label | Measured Value |
| ------------- | ------------- |
| I1 | 1.8 mA |
| I2/I3 | 0.15 mA |
| I4 | 0 mA |
| I5/IL | 1.64 mA |

**Part 2, Table 2**

Resistors Voltage Drop
| Voltage | Measured Magnitude| Calculated Voltages |
| ------------- | ------------- | ------------- |
| V1 | 8. 43 V | 4700 ohms * 1.8 mA = 8.46 V |
| V2 | 1.08 V | 6800 ohms * 0.15 mA = 1.02 V |
| V3 | 2.42 V | 15000 ohms * 0.15 mA = 2.25 V |
| V4 | 3. 49 V | 220000 ohms * 0 mA = 0 V | 

**Part 2, Table 3**

Thevenin and Norton Values
| | Measured | Calculated |
| ------------- | ------------- | ------------- |
| VTH | 9.69 V | x |
| IN | 2.55 mA | x |
| RTH | 3820 ohms | RTH =  |

## Discussion

Discussion Question 1: According to KCL, the current into a junction will equal the current out of a junction. Using the given schematic and an understanding of KCL, we can conclude that I1 = I2/3 + I4 + I5. If we use the measured values we see they are in agreeance with KCL since 1.8 mA = 0.15 mA + 0 mA + 1.64 mA.

Discussion Question 2: 

Discussion Question 3: 
Power Dissipated by resistors
|  | Power Dissipated, W | 
| ------------- | ------------- |
| R1 | ((1.8 mA)^2)*4700 = 0.0152 W |
| R2 | ((0.15 mA)^2)*6800 = 0.000153 W |
| R3 | ((0.15 mA)^2)*15000 = 0.0003375 W |
| R4 | ((0)^2)*220000 = 0 W |
| R5 | ((1.64 mA)^2)*2200 = 0.00592 W |
| Resistor Total | 0.0216 W |
| Power Supply | P = (V^2) / R = (100 V)^2 / 6680 ohms = 1.5 W |
The power delivered to the circuit is much larger than the power dissipated. This is because of other variables like the wires consuming power, along with losses associated with the plated within the breadboard.

Discussion Question 4: 

## Conclusion

To conclude, through the measurement of various components within series and parallel circuits, we were able to grasp the importance of Kirchhoff's Voltage and Current Laws, as well as Thevenin's theorem. Our study of Thevenin’s Theorem demonstrated how a circuit with many components can be replaced with an equivalent single voltage source and resistor model, while Kirchhoff's laws allowed us to study a small portion of the circuit. Overall, this lab reinforced the possible applications of KVL, KCL, and Thevenin’s Theorem in circuit analysis. KVL and KCL provide the foundation for understanding circuit behavior, while Thevenin’s Theorem offers a powerful tool for circuit simplification. Future work could explore additional circuit configurations, including those with dependent sources or AC circuits, to further expand on these concepts.