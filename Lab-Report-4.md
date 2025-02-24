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

Step 2: Construct the unity gain inverting op amp circuit shown in Figure 1. Using the potentiometer, collect data for Vout when changing Vin 9 for 9 different values. Record in a table and use a graph to compare expected values vs. actual values. The built circuit can be seen in Image 1.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/figure1.png) Figure 1

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9733.jpeg) Image 1

Step 3: Construct the moderate gain inverting op amp circuit shown in Figure 2. Using the function generator, connect Vi, then plot Vi vs. Vo. using channel 1 and 2 in the oscilloscope to calculate the gain of the circuit using the measured and known values. No picture was taken for step 3. 

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/figure2.png) Figure 2

Step 4: Construct the high gain inverting op amp circuit shown in Figure 3. Again, using the function generator, connect Vi, and plot Vi vs. Vo. using channel 1 and 2 of the oscilloscope to calculate the gain of the circuit using the measured and known values. The built circuit can be seen in Image 3.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/figure3.png) Figure 3

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9740.jpeg) Image 3

Step 5: Construct the voltage follower shown in Figure 4. Connect Vi to the function generator and plot Vi vs. Vo in channel 1 and 2 of the oscilloscope. Calculate the gain of the circuit, then change frequency to find the limiting frequency of the op amp. The built circuit can be seen in Image 4.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/figure4.png) Figure 4

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9741.jpeg) Image 4

Step 6: Construct the integrating op amp circuit shown in Figure 5. Connect Vi to the function generator and observe the behavior of the sine, square, and triangle waves. Observe if any changes occur when changing frequency or voltage. The built circuit can be seen in Image 5.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/figure5.png) Figure 5

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9744.jpeg) Image 5

Step 7: Construct the differentiating op amp circuit in shown in Figure 6. Again, connect Vi to the function generator and observe the behavior of the sine, square, and triangle waves. Observe if any changes occur when changing frequency or voltage. The built circuit can be seen in Image 6.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/figure6.png) Figure 6

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9755.jpeg) Image 6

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

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/graph.png)

**Part 1, Table 3**

Moderate Gain Inverting Op Amp Results
| CH 1 Max | CH 2 Min |
| -------- | -------- |
| 320 mV | -13.2 V |
Gain: 13.2 V / 0.32 V = 41.25
Ideal Gain: Rf / Ri = 330 Ω / 8.2 Ω = 40.244

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9738.jpeg)

**Part 1, Table 4**

High Gain Inverting Op Amp Results
| CH 1 Max | CH 2 Min |
| -------- | -------- |
| 20 mV | -14.4 V |
Gain: 14.4 V / 0.02 V = 710
Ideal Gain: Rf / Ri = 1.5*10^6 Ω / 1000 Ω = 1500

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9739.jpeg)

**Part 2, Table 5**

Voltage Follower Results
| CH 1 Max | CH 2 Min |
| -------- | -------- |
| 232 mV | 256 mV |
Gain: 0.256 V / 0.232 V = 1.1

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9742.jpeg)

The frequency was found to be in between 10 and 14 kHz. The instability started at 10 kHz and then the O-scope became completely un-reliable at 14 kHz.

**Integrating Op-Amp Results**

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9747.jpeg) Sine Wave

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9749.jpeg) Square Wave

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9748.jpeg) Triangle Wave

**Differentiating Op-Amp Results**

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9752.jpeg) Sine Wave

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9754.jpeg) Square Wave

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%204%20Photos/IMG_9753.jpeg) Triangle Wave

## Discussion

Part 1 Discussion 1: For Circuit 1, the expected gain was negative one since the two resistors used were equal, from our results the actual was very close except for the higher voltages. For Circuit 2, the expected gain was 41.25, with our circuit the actual gain was slightly less at 40.244, which is still very close. For Circuit 3, the expected gain was 1500, from our results the actual was 710, which is low but also likely to due to the output voltage limitations of op-amps. For Circuit 4, the expected gain was 1, from our results we found the gain to be 1.1, which is very close. For Circuit 5, the expected gain was -(1/( 1 nF * 220 kOhms)), while also integrating the input voltage. Our circuit demonstrated this relatively well by integrating the input voltage as seen in the images below. For Circuit 6, the expected gain was -( 1 nF * 220 kOhms), while also differentiating the input voltage. Our circuit demonstrated this relatively well by differentiating the input voltage as seen in the images below.

Part 1 Discussion 2: The maximum output voltage of an op-amp circuit is limited by the power supply voltages and the internal design of the op-amp. This was seen in the lab with clipping when the input signal and gain caused the output to reach the limits, the op-amp saturated, resulting in a flattening of the output voltage. Also, there are positive and negative limits at higher voltages due to internal decreases in voltage, resulting in lower than expected values for the output voltage.

Part 1 Discussion 3: No, the LM741 op-amp is not symmetric. Even though it operates with both positive and negative voltages, the performance of positive vs. negative output voltages is not quite the same. Overall, the LM741’s internal design of mismatched NPN and PNP transistors causes its positive and negative voltage responses to be slightly unequal.

Part 2 Discussion 1: Yes, they did behave as we expected for the integrating and differentiating op-amps. For example, as seen in the sine wave of the integrating op-amp, the output(Ch2) can be seen as a positive cosine wave. This is because the integral of the input (sine) is negative cosine, however the op-amp has a negative gain so the expected output would be positive cosine, which it was. Also, as seen in the sine wave of the differentiating op-amp, the output(Ch2) can be seen as a negative cosine wave. This is because the derivative of the input (sine) is positive cosine, however the op-amp has a negative gain so the expected output would be negative cosine, which it was.


## Conclusion

In this lab, six different op-amp circuits were successfully built and analyzed, including inverting amplifiers, voltage followers, and both differentiating and integrating op-amps. The observed outputs closely aligned with theoretical predictions, demonstrating the versatility and precision of operational amplifiers in signal processing. These results highlight the importance of understanding op-amp behavior for designing complex electronic systems, as well as their versatility in amplifying signals from various outputs.

Figures used from "Lab4 - Operational Amplifiers.docx" found on Canvas.


