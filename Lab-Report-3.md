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
| Resistor Nominal Value (ohms) | Actual Value (ohms) |
| ------------- | ------------- |
| 270 | . |
| 1000 | . |
| 2200 | . |

**Part 1, Table 2**

Measurements in a circuit with an LED directly connected to a switch
| Test Point | Voltage - Switch On | Voltage - Switch Off |
| ------------- | ------------- | ------------- |
| T2 | V | V |
| T3 | V | V |
| Component | Voltage Across - Switch On | Voltage Across - Switch Off |

| ------------- | ------------- | ------------- |
| R1 | V | V |
| LED1 | V | V |
| S1 | V | V |
|  | Current Through - Switch On (Ohms) | Current Through - Switch Off (Ohms) |

| ------------- | ------------- | ------------- |
| LED1 | V | V |

**Part 1, Table 3**

Measurements in a circuit with an LED connected through a transistor
| Test Point | Voltage - Switch On | Voltage - Switch Off |
| ------------- | ------------- | ------------- |
| T2 | V | V |
| T3 | V | V |
| T5 | V | V |
| T6 | V | V |
| Component | Voltage Across - Switch On | Voltage Across - Switch Off |

| ------------- | ------------- | ------------- |
| R1 | V | V |
| LED1 | V | V |
| R2 | V | V |
| S1 | V | V |
|  | Current Through - Switch On (Ohms) | Current Through - Switch Off (Ohms) |

| ------------- | ------------- | ------------- |
| LED1 | 0 | 0 |
| R2 | 0 | 0 |

**Part 1, Table 4**

Controlling LED current using a transistor
| Test Point | Voltage - Dim LED | Voltage - Midpoint 1 | Voltage - Midpoint 2 | Voltage - Bright LED |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| T2 | V | V | V | V |
| T3 | V | V | V | V |
| T5 | V | V | V | V | 
| T6 | V | V | V | V |
| Component | Voltage Across - Dim LED | Voltage Across - Midpoint 1 | Voltage Across - Midpoint 2 | Voltage Across - Bright LED |
| ------------- | ------------- | ------------- |------------- |------------- |
| R1 | V | V | V | V |
| LED1 | V | V | V | V |
| R2 | V | V | V | V |
|  | Current Through - Dim LED | Current Through - Midpoint 1 | Current Through - Midpoint 2 | Current Through - Bright LED |
| ------------- | ------------- | ------------- |------------- |------------- |
| LED1 | 0 | 0 |
| R2 | 0 | 0 |
| Gain | 0 | 0 |


**Part 2, Table 5**

Controlling motor current and speed using a transistor
| Test Point | Voltage - Dim LED | Voltage - Midpoint 1 | Voltage - Midpoint 2 | Voltage - Bright LED |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| T2 | V | V | V | V |
| T3 | V | V | V | V |
| T5 | V | V | V | V | 
| T6 | V | V | V | V |
| Component | Voltage Across - Dim LED | Voltage Across - Midpoint 1 | Voltage Across - Midpoint 2 | Voltage Across - Bright LED |
| ------------- | ------------- | ------------- |------------- |------------- |
| R1 | V | V | V | V |
| M1 | V | V | V | V |
| R2 | V | V | V | V |
|  | Current Through - Dim LED | Current Through - Midpoint 1 | Current Through - Midpoint 2 | Current Through - Bright LED |
| ------------- | ------------- | ------------- |------------- |------------- |
| M1 | 0 | 0 |
| R2 | 0 | 0 |
| Gain | 0 | 0 |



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

