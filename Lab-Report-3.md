# Labratory Report for Lab 3 of BAE305 Spring 2025
## Lab 3: Transistors as Switches
- 2/5/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
The purpose of this lab is to understand the functions and uses of diodes and transistors. In order to accomplish this, a transistor and a switch will be used to control the current running through an LED and a motor. 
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

Step 1: Use a DMM to verify the resistances of the provided resistors are within the tolerance range. Keep if they are, replace if they are not.

Step 2: Build the circuit in figure 3 and measure each of the voltages noted within figure 3 with the switch on and off. Also measure the component voltages with the switch both on and off. Record all of these results in a table. Using the voltage measurements, we can find the current for the LED using our measured values of resistances in Ohm's Law.

Step 3: Build the circuit in figure 4 and measure the voltages of the test points and component voltages, taking voltage measurements for both the switch on and off. Record the measurements in a table. Using the measured voltage values, calculate the current through the LED and R2 using Ohm's Law.

Step 4: Build the circuit in figure 5 and adjust the potentiometer to have a dim LED, a midpoint 1, midpoint 2, and bright LED. Measure the voltages of the test points and component voltages using each of the potentiometer set points. Record the measurements in a table. Using the measured voltage values, calculate the current through the LED and R2 using Ohm's Law. Create a graph to depict the current differences, as well as a graph for different voltage values.

Step 5: Build the circuit in figure 5 and adjust the potentiometer to have a slow motor, a midpoint 1, midpoint 2, and fast motor. Measure the voltages of the test points and component voltages using each of the potentiometer set points. Record the measurements in a table. Using the measured voltage values, calculate the current through the motor and R2 using Ohm's Law. Create a graph to depict the current differences, as well as a graph for different voltage values.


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

Part 1 Discussion 1:

Part 1 Discussion 2:

Part 2 Discussion 1:

Part 2 Discussion 2:


## Conclusion

