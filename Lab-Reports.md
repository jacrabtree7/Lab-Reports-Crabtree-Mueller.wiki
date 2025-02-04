# Labratory Report for Lab 1 of BAE305 Spring 2025
## Lab 1: Knowing Your Instruments
- 2/3/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
The purpose of this lab is to explore and understand different equipment that will be used within the laboratory setting. We measured resistance, capacitance, and voltage using a DMM and O-scope. We used the function generator and DCPS to create current and voltage outputs. We created a repository within github to store all of our lab reports, which are created as a wiki. These results include our measurements corresponding to the resistors and capacitors we were given, as well as the concepts that were developed throughout the procedure.
## Materials
- 4 resistors
- 4 capacitors
## Assembly Procedures
There are no assembly procedures required for this lab since no circuits were required to be assembled, except for those used to test measurements (See Test Procedures).
## Test Equipment
- Fluke Digital Multimeter (DMM)
- Function Generator
- Oscilloscope
- DC Power Supply
## Test Procedure
  Step 1: First we used the DMM to measure the resistance in each given resistor, these values were then compared to the value we determined by the colored bands.

https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%201/Photos/IMG_4154.jpeg

This image shows the resistor being measured using the DMM. 

Step 2: Next, we used the Fluke DMM to measure the capacitance of the four given capacitors.

https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%201/Photos/IMG_4152.jpeg

This image shows us using the Fluke DMM to measure the capacitance of an electrolytic capacitor. 

Step 3: After that we began to use the DC Voltage Generator and measured the output for different voltages and different modes using the DMM.

https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%201/Photos/IMG_4155.jpeg

This image shows the shows the DMM being used to measure the output of the voltage generator while in the variable output mode and set to 12V. 

Step 4: Lastly, the DC Voltage Generator was connected to the function generator and used to produce a sine wave. 

https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%201/Photos/IMG_4156.jpeg

This image shows the function generated when we connected the resistor DC Voltage generator to the function generator. 

## Test Results
The results obtained for Step 1 are recorded in the table below.

Resistor Values Table
| Resistor Color | Expected Value Ω | Maximum Value Ω | Minimum Value Ω | Measured Value Ω |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Red Red Gold Gold | 2.2 | 2.31 | 2.09 | 2.27 |
| Brown Green Brown Gold | 150 | 157.5 | 142.5 | 150 |
| Orange Orange Red Gold | 3300 | 3465 | 3135 | 3298 |
| Brown Black Blue Gold | 10 M | 10.5 M | 9.5 M | 10.24 M |

Since resistors do not have polarity, it the leads can be placed on either side. All of our resistors except for one fell within tolerance, so we had to trade one of them out.

The results obtained for Step 2 are recorded in the table below.

Capacitor Values Table
| Capacitor Name | Expected Value F | Maximum Value F | Minimum Value F | Measured Value F |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Capacitor 1 | 10 μ | 12 μ | 8 μ | 10.43 μ |
| Capacitor 2 | 1 μ | 1.1 μ | 0.9 μ | 1.1 μ |
| Capacitor 3 | 1 p | 1.1 p | 0.9 p | 1.35 p |
| Capacitor 4 | 22 p | 23.1 p | 20.9 p | 0.3 n |

Our instruments did agree with the expected values except for our last capacitor since the actual value was below the minimum capacitance measurement for the Fluke DMM. The capacitor we were given had an expected value of 22 pico-Farads and the minimum measurement was 300 pico-Farads. Polarity does matter for electrolytic capacitors so we had to ensure our leads were on the corrects legs of the capacitor by placing the positive lead on the longer leg (anode). Also, due to the construction of breadboards and capacitors we had to measure outside of the breadboard or the capacitor would then be in parallel.

The results obtained for Step 3 are recorded in the table below.

DM Measured Voltage Values Table
| Set Output Voltage  | Variable Output Port Measurement | 3.3/5.0 V Output Measurement  |12 V Output Measurement | 
| ------------- | ------------- | ------------- | ------------- | 
| +1.5 V | 1.502 V | 5.161 V | 11.85 V | 
| +7 V | 6.99 V | 5.161 V | 11.85 V | 
| +12 V | 12.02 V | 5.161 V | 11.85 V | 

The results obtained for Step 4 are recorded in the table below.

O-Scope Measurement Values
| Method Name | Amplitude | Frequency |
| ------------- | ------------- | ------------- |
| Counting Squares | 5.0 V | 4.54 kHz |
| Using the Movable Cursors | 5.08 V| 4.54 kHz |
| O-Scope Measurement Features | 5.3 V | 4.51 kHz |
| Fluke DMM | 3.590 V | 4.511 kHz |

## Discussion

Discussion Question 1: The DC Voltage Generator and the DMM do agree for the variable voltage output, but not for the other ports. This is because the 12V and 3.3/5.0 V output ports output constant voltage corresponding to their value regardless of the set output value. This leads to the DMM measuring 11.85 V or 5.161 V, even when the output is set to 1.5 or 7 V.

Discussion Question 2: In this case the DMM did agree with the O-Scope measurement for amplitude, but not for voltage. This is because the DMM using RMS or root mean squared for AC signals. This will lead to a slightly lower value when compared to the O-Scope as seen by the table.

## Conclusion
Overall, we gained a better understanding of our lab equipment by using the DMM to measure our resistors and capacitors, in which one resistor did fall out of range, so we replaced it. We also refreshed our oscilloscope skills and explored the DC power supply to understand the voltage options. This lab was a great way to learn and refresh knowledge on equipment we will be using the rest of the semester.

