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

Step 5: Next, we built the circuit shown in Schematic 2 on the prototyping breadboard using the given resistors and wires. the built circuit can be seen in Image 2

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

Schematic 1 Circuits Voltage Drops
| Resistor Value (ohms) | Voltage Drop (V) |
| ------------- | ------------- |
| 1000 | 1.215 |
| 2200 | 2.67 |
| 5100 | 6.123 |

**Part 2, Table 1**

Resistor 5 Current and Voltage Drop
|  | Measured | 
| ------------- | ------------- |
| VL | 3.515 V |
| IL | 1.64 mA |


**Part 2, Table 2**

Current Through Resistors
| Current  | Measured Currents | Calculated Currents |
| ------------- | ------------- | ------------- |
| I1(IR1) | 0.51 mA | 2.33V/4700 ohms = 0.50 mA |
| I2(IR2) | 0.46 mA | 3.05V/6800 ohms = 0.45 mA |
| I3(IR4) | 0.06 mA | 9.67V/220000 ohms = 0.04 mA |
This verifies KCL because at the junction I1 = I2 + I3. With these measurements, this is verified since 0.50 mA = 0.45 mA + 0.04 mA.

**Part 2, Table 3**

Resistor Voltage Drops
| Voltage | Measured Magnitude | Calculated Voltages|
| ------------- | ------------- | ------------- |
| V1 | 2.33 V| 0.51 mA * 4700 ohms = 2.397 V |
| V2 | 3.05 V| 0.46 mA * 6800 ohms = 3.128 V |
| V3 | 6.63 V | 0.46 mA * 15000 ohms = 6.9 V |
| V4 = V5 | 9.67 V | 0.06 mA * 220000 ohms = 12.9 V |
This verifies KVL because within the loop, 12-V1-V2-V3 = 0. With these measurements, this is verified since 12 V - 2.33 - 3.05 - 6.63 is approximately zero. Also within the second loop, V4 - V3 - V2 = 0, which is verified since 9.67 - 3.05 - 6.63 V is approximately zero.

**Part 2, Table 4**

Thevenin and Norton Values
| | Calculated |
| ------------- | ------------- |
| VTH | VTH = VIn = 12 V |
| RTH | RTH = 4700 ohms + (1/((1/(6800 ohms + 15000 ohms))+(1/220000 ohms)) = 24530 ohms |
| IN | IN = VTH / RTH = 9.67 V / 24530 ohms = 0.394 mA |
| VL | VTH * RL / (RL+RTH) = 12 V * 2200 ohms /(2200 + 24530 ohms) = 0.97 V |
| IL | IL = 0.97 V / 2200 ohms = 0.441 mA |

## Discussion

Discussion Question 1:  
**Resistor Power Dissipation**
|  | Power Dissipated, W | 
| ------------- | ------------- |
| R1 | (.51^2)*4700=0.00122247 |
| R2 | (.46^2)*6800=.0014389 |
| R3 | (.46^2)*15000=.003174 |
| R4 | (.06^2)*220000=.000792 |

**Branch Power Dissipation**
| Branch | Power Dissipated, W | 
| ------------- | ------------- |
| 1 | (2.33)(.51mA)=.0011883 |
| 2 | (3.05)(.46mA)=.001403 |
| 3 | (6.63)(.06mA)=.0003978 |

Power In = (12V)^2 / 24530 ohms = .0058 W

The calculated total power in will be .0058 W, where the measured power dissipated adds up to .0065 W. There is a slight difference in power, as there is power dissipated in wires and resistors. 

Discussion Question 2: ITH will be close to equal to IL because RTH is so much greater than RL. This is because the formula for ITH is VTH/RTH while the formula for IL is VTH/(RTH+RL). Since our RTH is more than ten times greater than our RL, the two currents will be very close to equal. These values are much less than our measured values for IL and VL. This is most likely due to an error in measurements, calculations, or some other form of human error.

## Conclusion

To conclude, through the measurement of various components within series and parallel circuits, we were able to grasp the importance of Kirchhoff's Voltage and Current Laws, as well as Thevenin's theorem. Our study of Thevenin’s Theorem demonstrated how a circuit with many components can be replaced with an equivalent single voltage source and resistor model, while Kirchhoff's laws allowed us to study a small portion of the circuit. Overall, this lab reinforced the possible applications of KVL, KCL, and Thevenin’s Theorem in circuit analysis. KVL and KCL provide the foundation for understanding circuit behavior, while Thevenin’s Theorem offers a powerful tool for circuit simplification. Future work could explore additional circuit configurations, including those with dependent sources or AC circuits, to further expand on these concepts.