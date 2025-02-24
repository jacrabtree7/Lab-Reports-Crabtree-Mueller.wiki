# Labratory Report for Lab 4 of BAE305 Spring 2025
## Lab 4 - Go Big: Operational Amplifiers
- 2/12/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
The purpose of this lab is to learn how to build circuits using operational amplifiers in order to understand the functionality of the amplifiers. We will build circuits of low, medium, and high gain, as well as integrating and differentiating circuits to observe the different functions of the circuits and how each amplifying circuit effects the voltage gain.
## Materials and Equipment
- Bread Board 
- Two DC Power supplies 
- Digital Multimeter 
- Function Generator 
- Oscilloscope 
- 9 Resistors (1 kΩ, 4.7 kΩ, 8.2 kΩ, two 68 kΩ, 150 kΩ, 270 kΩ, 330 kΩ, 1.5 MΩ)
- 2 Capacitors (1nF and 100 nF) 
- LM741 Op Amp 
- 1 kΩ trimmer potentiometer
## Methods

Step 1: Measure and verify resistor and capacitor values are within tolerance.

Step 2: Construct the unity gain inverting op amp circuit in image _. Using the potentiometer, collect data for Vout when changing Vin 9 for 9 different values. Record in a table and use a graph to compare expected values vs. actual values.

Step 3: Construct the moderate gain inverting op amp circuit in image _. Using the function generator, connect Vi, then plot Vi vs. Vo. using channel 1 and 2 in the oscilloscope to calculate the gain of the circuit using the measured and known values.

Step 4: Construct the high gain inverting op amp circuit in image _. Again, using the function generator, connect Vi, and plot Vi vs. Vo. using channel 1 and 2 of the oscilloscope to calculate the gain of the circuit using the measured and known values.

Step 5: Construct the voltage follower in image _. Connect Vi to the function generator and plot Vi vs. Vo in channel 1 and 2 of the oscilloscope. Calculate the gain of the circuit, then change frequency to find the limiting frequency of the op amp.

Step 6: Construct the integrating op amp circuit in image _. Connect Vi to the function generator and observe the behavior of the sine, square, and triangle waves. Observe if any changes occur when changing frequency or voltage. 

Step 7: Construct the differentiating op amp circuit in image _. Again, connect Vi to the function generator and observe the behavior of the sine, square, and triangle waves. Observe if any changes occur when changing frequency or voltage. 

## Test Results

**Part 1, Table 1**

Measure Resistor and Capacitor Values
| Resistor/Capacitor Expected Value | Measured Value |
| ------------- | ------------- |
| Potentiometer: 10k |  |
| 1 kΩ | 933 Ω |
| 4.7 kΩ | 4.69 kΩ |
| 8.2 kΩ | 8.08 kΩ |
| 68 kΩ | 67.5 kΩ |
| 68 kΩ | 66.6 kΩ |
| 150 kΩ | 147.4 kΩ |
| 270 kΩ | 266.4 kΩ |
| 330 kΩ | 334 kΩ |
| 1.5 mΩ | 1.483 mΩ |
| 0.1 μF | 0.102 μF |
| 1 nF | 1.35 nF |
Note: The DMM only reads to 1.35 nF, therefore we can assume capacitor falls within range.

**Part 1, Table 2**

Vi vs. Vo with Potentiometer
| Vin (V) | Vout (V) |
| ------------- | ------------- |
| -15.01 | 14.24 |
| -14.00 | 13.82 |
| -11.99 | 11.84 |
| -4.98 | 4.93 |
| 0.009 | 0.009 |
| 5.01 | -4.91 |
| 12.01 | -11.82 |
| 13.99 | -12.90 |
| 15.00 | -12.90 |
PUT GRAPH DOWN HERE

**Part 1, Table 3**

Moderate Gain Inverting Op Amp
| CH 1 Max | CH 2 Min |
| -------- | -------- |
| 320 mV | -13.2 V |
Gain: 13.2 V / 0.32 V = 41.25
Ideal Gain: Rf / Ri = 330 Ω / 8.2 Ω = 40.244

**Part 1, Table 4**

High Gain Inverting Op Amp
| CH 1 Max | CH 2 Min |
| -------- | -------- |
| 20 mV | -14.4 V |
Gain: 14.4 V / 0.02 V = 710
Ideal Gain: Rf / Ri = 1.5*10^6 Ω / 1000 Ω = 1500

**Part 2, Table 5**

Voltage Follower
| CH 1 Max | CH 2 Min |
| -------- | -------- |
| 232 mV | 256 mV |
Gain: 0.256 V / 0.232 V = 1.1


## Discussion

Part 1 Discussion 1: Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain. 

Part 1 Discussion 2: Comment on the limits of op-amp circuits with respect to maximum output voltage. 

Part 1 Discussion 3: Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance? 

Part 2 Discussion 1: Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.  


## Conclusion


