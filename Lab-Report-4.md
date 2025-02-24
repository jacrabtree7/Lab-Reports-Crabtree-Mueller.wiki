# Labratory Report for Lab 3 of BAE305 Spring 2025
## Lab 3: Transistors as Switches
- 2/5/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
The purpose of this lab is to understand the functions and uses of diodes and transistors. In order to accomplish this, multiple circuits were constructed using not only transistors and diodes, but also visible output devices like LED's and motors. With these visible outputs we were able to adjust the inputs of the circuits built and observe the effects. Overall, we learned that transistors are incredibly important electrical components and have many uses, such as acting as a switch.
## Materials and Equipment
- Fluke Digital Multimeter (DMM)
- DC Power Supply
- 3 resistors (2.2Ω, 270Ω, 1kΩ)
- LED
- Sliding Switch
- Electric Motor
- NTE 125 Diode
- 1kΩ trimmer potentiometer
- TIP31C transistor
## Methods

Step 1: Use a DMM to verify the resistances of the provided resistors are within the tolerance range. Keep if they are, replace if they are not. Results for this step can be found in Table 1.

Step 2: Build the circuit in Figure 3 and measure each of the voltages noted within Figure 3 with the switch on and off. Also measure the component voltages with the switch both on and off. Record all of these results in a table. Results for this step can be found in Table 2. Using the voltage measurements, we can find the current for the LED using our measured values of resistances in Ohm's Law. The circuit in the "switch on" state can be seen in Image 1.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/figure3.png)Figure 3

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/IMG_9591.jpg) Image 1

Step 3: Build the circuit in Figure 4 and measure the voltages of the test points and component voltages, taking voltage measurements for both the switch on and off. Record the measurements in a table. Using the measured voltage values, calculate the current through the LED and R2 using Ohm's Law. The circuit in the "switch off" state can be seen in Image 2.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/figure4.png) Figure 4

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/IMG_9589.jpg) Image 2

Step 4: Build the circuit in Figure 5 and adjust the potentiometer to have a dim LED, a midpoint 1, midpoint 2, and bright LED. Measure the voltages of the test points and component voltages using each of the potentiometer set points. Record the measurements in a table. Using the measured voltage values, calculate the current through the LED and R2 using Ohm's Law. Create a graph to depict the current differences, as well as a graph for different voltage values. The circuit in the "dim LED" state can be seen in Image 3.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/figure5.png) Figure 5

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/IMG_9588.jpg) Image 3

Step 5: Build the circuit in Figure 5 and adjust the potentiometer to have a slow motor, a midpoint 1, midpoint 2, and fast motor. Measure the voltages of the test points and component voltages using each of the potentiometer set points. Record the measurements in a table. Using the measured voltage values, calculate the current through the motor and R2 using Ohm's Law. Create a graph to depict the current differences, as well as a graph for different voltage values. The circuit in the "fast motor" state can be seen in Image 4.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/figure6.png) Figure 6

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/IMG_9590.jpg) Image 4


## Test Results

**Part 1, Table 1**

Schematic 1 Circuits Voltage Drops
| Resistor Nominal Value (ohms) | Actual Value (ohms) |
| ------------- | ------------- |
| 270 | 264.3 |
| 1000 | 996 |
| 2.2 | 2.7 |

**Part 1, Table 2**

Measurements in a circuit with an LED directly connected to a switch
| Test Point | Voltage - Switch On | Voltage - Switch Off |
| ------------- | ------------- | ------------- |
| T2 | 1.96 V | 4.98 V |
| T3 | 0 V | 3.52 V |
| Component | Voltage Across - Switch On | Voltage Across - Switch Off |
| R1 | 3.02 V |  0 V |
| LED1 | 1.972 V | 0.04 V |
| S1 | 0 V | 3.61 V |
| | Current Through - Switch On (Ohms) | Current Through - Switch Off (Ohms) |
| LED1 | 11.08 mA | 0.01 mA |

**Part 1, Table 3**

Measurements in a circuit with an LED connected through a transistor
| Test Point | Voltage - Switch On | Voltage - Switch Off |
| ------------- | ------------- | ------------- |
| T2 | 1.98 V | 4.99 V |
| T3 | 0.019 V | 3.563 V |
| T5 | 0.67 V | 0 V |
| T6 | 5.00 V | 0 V |
| Component | Voltage Across - Switch On | Voltage Across - Switch Off |
| R1 | 2.99 V | 0 V |
| LED1 | 1.975 V | 0.057 V |
| R2 | 4.15 V | 0 V |
| S1 | 0 V | 4.15 V |
| | Current Through - Switch On (Ohms) | Current Through - Switch Off (Ohms) |
| LED1 | 10.99 mA | 0.01 mA |
| R2 | 4.22 mA | 0.01 mA |

**Part 1, Table 4**

Controlling LED current using a transistor
| Test Point | Voltage - Dim LED | Voltage - Midpoint 1 | Voltage - Midpoint 2 | Voltage - Bright LED |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| T2 | 4.90 V | 4.59 V | 2.201 V | 1.99 V |
| T3 | 4.22 V | 2.69 V | 0.188 V | 0.019 V |
| T5 | 0.534 V | 0.58 V | 0.61 V | 0.701 V | 
| T6 | 0.543 V | 0.585 V | 0.727 V | 4.99 V |
| Component | Voltage Across - Dim LED | Voltage Across - Midpoint 1 | Voltage Across - Midpoint 2 | Voltage Across - Bright LED |
| R1 | 0.075 V | 0.40 V | 2.83 V | 3.00 V |
| LED1 | 1.69 V | 1.794 V | 1.93 V | 1.977 V |
| R2 | 0.002 V | 0.014 V | 0.087 V | 4.4 V |
| | Current Through - Dim LED | Current Through - Midpoint 1 | Current Through - Midpoint 2 | Current Through - Bright LED |
| LED1 | 0.29 mA | 1.41 mA | 10.39 mA | 10.97 mA |
| R2 | 0.02 mA | 0.03 mA | 0.13 mA | 0.23 mA |
| Gain | 0.29 / 0.01 = 30 | 01.41 / 0.03 = 47 | 10.39 / 0.13 =  79.9 | 10.97 / 0.23 = 47.7|

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/dimmingledgraph.png)
This graph shows the relationship between the input voltage and IB, IC, Gain, and VCE. IB values were multiplied by 100 to make the graph easier to understand. The units for IB and IC are mA and the units for VCE is volts.

**Part 2, Table 5**

Controlling motor current and speed using a transistor
| Test Point | Voltage - Slow Motor | Voltage - Midpoint 1 | Voltage - Midpoint 2 | Voltage - Fast Motor |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| T2 | 4.88 V | 4.88 V | 4.86 V | 4.86 V |
| T3 | 4.10 V | 2.99 V | 1.24 V | 0.699 V |
| T5 | 0.642 V | 0.669 V | 0.678 V | 0.702 V | 
| T6 | 0.95 V | 1. 32 V | 2.41 V | 4. 99 V |
| Component | Voltage Across - Slow Motor | Voltage Across - Midpoint 1 | Voltage Across - Midpoint 2 | Voltage Across - Fast Motor |
| R1 | 0.11 V | 0.12 V | 0.14 V | 0.162 V |
| M1 | 1.67 V | 2.36 V | 3.73 V | 4.71 V |
| R2 | 0.319 V | 0.370 V | 0.39 V | 4.82 V |
| | Current Through - Slow Motor | Current Through - Midpoint 1 | Current Through - Midpoint 2 | Current Through - Fast Motor |
| M1 | 43 mA | 38 mA | 31 mA | 25 mA |
| R2 | 0.38 mA | 0.35 mA | 0.27 mA | 0.22 mA |
| Gain | 43 / 0.38 =  113.16 | 38 / 0.35 =  108.57 | 31 / 0.27 = 114.81 | 25 / 0.22 =  113.64 |

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%203%20Photos/motorgraph.png)
This graph shows the relationship between the input voltage and IB, IC, Gain, and VCE. IB values were multiplied by 100 to make the graph easier to understand. The units for IB and IC are mA and the units for VCE is volts.

## Discussion

Part 1 Discussion 1: For circuit 1, the current through the LED was 11.08 mA, while the current through the LED for circuit 2 was 10.99 mA. The currents are expected to be the same since the switch and the transistor are effectively doing the same thing, however the small drop can be explained by the voltage drop caused by the transistor.

Part 1 Discussion 2: The voltage drop across the transistor when the LED is on was 0.019 V. Since 0.019 is much less than the maximum voltage drop of 1.2 V, we can certainly say that we are in the saturation region. As the voltage into the base increases up to the saturation max, more current will flow from the collector to the emitter, meaning as voltage at the base is increased, current through the collector will also increase.

Part 2 Discussion 1: The voltage drop across the transistor when the motor was in the fast setting was 0.699 V. This much greater than the VCE of the circuit that drove LED. However, it is still less than the saturation max of 1.2 V, meaning the transistor is operating within the saturation region.

Part 2 Discussion 2: The current going through the motor in the fast setting was 25 mA, compared to 11.08 mA for the LED. Since 25 > 11.08 and the switch was barely able to accommodate the LED, the transistor's gain is required for the motor to function in this current circuit.


## Conclusion
This experiment demonstrated the use of a bipolar junction transistor (BJT) as a switch to control current flow through an LED and a motor. When a sufficient base-emitter voltage was applied, the transistor entered saturation mode, allowing maximum current flow through the collector-emitter path to power the load. The results confirm the transistor’s effectiveness as an electronic switch, illustrating its critical role in controlling high-power components with low-power input signals in circuit design. It could be suggested this lab be shorter, as it was hard to collect all the necessary data in the given amount of time.

