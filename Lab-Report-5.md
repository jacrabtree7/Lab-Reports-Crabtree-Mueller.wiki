# Labratory Report for Lab 5 of BAE305 Spring 2025
## Lab 5 - The Brain: Microcontrollers
- 2/26/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary

This lab focuses on using an Arduino microcontroller to control a blinking LED, providing a hands-on introduction to basic digital output and microcontroller programming. The experiment involves writing a simple program using the Arduino IDE to make an LED turn on and off at regular intervals. Key concepts explored include pin configuration, setting pin modes, using delay functions, and uploading code to the microcontroller. This project helps build a foundational understanding of how microcontrollers interact with external components, laying the groundwork for more advanced electronic circuits and embedded systems. 

## Materials and Equipment
- 330Ω and 10kΩ Resistor 
- Oscilloscope 
- Computer running arduino IDE
- Arduino 
- Photoresistor 
- 10 kΩ potentiometer
- LED
## Methods

Step 1: Download the Arduino IDE software from the Arduino website. 

Step 2: We connected the Arduino UNO to our computer, then opened the Arduino IDE program. We then made sure the program was connected to the board and correct COM port. 

Step 3: Assemble the circuit in the Part 1 schematic, which is also pictured in the Part 1 photo. Download and open the Blink program for the LED. Initiate the Blink program to causing the LED to blink. Adjust the program code to a value just when the LED seems to stop blinking.

Part 1 schematic: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/part1.png)

Part 1 photo: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/IMG_0122.jpg)

Step 4: Assemble the Part 2 schematic, also pictured in Part 2 photo, using the potentiometer. Download and open the Analog Read Serial program. Run the program with the circuit connected and use the serial monitor tool to observe the program operation and turn the potentiometer to ensure correct function of the program. Observe how the potentiometer values effect the brightness of the LED. 

Part 2 schematic: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/part2.png)

Part 2 photo: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/IMG_0124.jpg)

Step 5: Assemble the Part 3 schematic, pictured in Part 3 photo, replacing the potentiometer from Step 4 with a photo resistor. Using the same program as step 4, use the serial monitor to observe how the value changes when the photoresistor is subjected to bright lights versus being covered. Edit the code to include if-else statements to only turn on the LED when below a certain brightness.

Part 3 schematic: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/part3.png)

Part 3 photo: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/IMG_0126.jpg)

Step 5: Assemble the Part 4 schematic. Still using the code from part 3, change the program to use a map function to read and write the voltage from the potentiometer. Connect the oscilloscope to the LED and monitor the function of the potentiometer when the potentiometer knob is turned and observe the brightness of the LED.

Part 4 schematic: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/part4.png)



## Test Results

**Part 1 Code:**

void setup() {
  pinMode(LED_BUILTIN, OUTPUT); 
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  
  delay(1000);                      
  digitalWrite(LED_BUILTIN, LOW);  
  delay(1000);                     
}

   The first section initializes LED_BUILTIN as an output. The second section is a loop that turns the LED on, wait, then turns the LED off and then waits repeatedly.

**Part 2 Code:**

void setup() { 
  Serial.begin(9600); 
  pinMode(LED_BUILTIN, OUTPUT); 
} 

void loop() { 
  int sensorValue = analogRead(A0); 
  Serial.println(sensorValue); 
  delay(1); 
  digitalWrite(LED_BUILTIN, HIGH);  
  delay(sensorValue);                      
  digitalWrite(LED_BUILTIN, LOW);
  delay(sensorValue);                
} 

   The first section initializes LED_BUILTIN as an output and serial communication at 9600 bits per second. The second section is a loop that creates a variable defined by analog pin zero, this variable is then printed on the serial monitor. Then, the LED is turned on, a waiting duration defined by the variable sensorValue occurs, then the LED turns off and a waiting duration defined by the variableSensor value occurs again. This allows us to use the potentiometer to control the delay duration between blinks of the LED.

**Part 3 Code:**

void setup() { 
  Serial.begin(9600); 
  pinMode(LED_BUILTIN, OUTPUT); 
} 
 
void loop() { 
  int sensorValue = analogRead(A0); 
  Serial.println(sensorValue); 
  if(sensorValue < 500){ 
 digitalWrite(LED_BUILTIN, HIGH); 
  } 
  else{ 
 digitalWrite(LED_BUILTIN, LOW); 
  } 
} 

   The first section initializes LED_BUILTIN as an output and serial communication at 9600 bits per second. The second section is a loop that creates a variable defined by analog pin zero, this variable is then printed on the serial monitor. Then, an if, else loop is used to turn on the LED when sensorValue is less than 500, otherwise the LED will be off. This allows us to set a threshold of lightness as which the LED will turn on, similar to a nightlight.

**Part 4 Code:**

void setup() { 
  Serial.begin(9600); 
  pinMode(LED_BUILTIN, OUTPUT); 
} 
 
void loop() { 
  int sensorValue = analogRead(A0); 
  Serial.println(sensorValue); 
  map(sensorValue, 0, 1023, 0, 255)
  analogwrite(6, sensorvalue)
} 

   The first section initializes LED_BUILTIN as an output and serial communication at 9600 bits per second. The second section is a loop that creates a variable defined by analog pin zero, this variable is then printed on the serial monitor. Then, the variable sensorValuye is mapped from 0-255 and then outputted as PWM to the LED. This allows us to use the potentiometer to control the brightness of the LED.

## Discussion

Part 1 Discussion a: The value we found was 15 milliseconds. This was when the blinking of LED was unable to be perceived.

Part 1 Discussion b: This concept can be seen in movies and monitors where the screen is blinking at a certain frequency or refresh rate, but our eyes perceive it as being still or constantly lit. Also, most lights used for illumination in buildings are blinking constantly, but to our eyes, they seem to stay on with no blinking.

Part 2 Discussion a: Analog has infinite values, while digital only has 1 or 0. Although, digital can take on more values there will always just be high and low.

Part 2 Discussion b: Some examples for analog signals could be ting with many values like temperature or the speed of a car. the two states of a digital signal are high or low, also known as on or off.

Part 2, Discussion c: As we increased the resistance of the potentiometer the refresh began to decrease, meaning the values appeared slower on the serial monitor display. However, when we began to decrease the resistance to low values, the values displayed by the serial monitor were constantly refreshing, indicating a higher refresh rate.

Part 3, Discussion a: Yes, the LED did turn on and off immediately. This is because the signal being received by the LED in this circuit configuration is digital, meaning there is no in between states for the LED brightness.

Part 4, discussion a: As we increased the the value read from the potentiometer, the brightness of the LED increased, also the period of the signal increased. This is because our potentiometer was mapped to the PWM output for the LED, meaning as the potentiometer was set to more resistance, the LED would receive a higher PWM signal, and therefore be brighter.

Low brightness: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/IMG_0132.jpg)

Mid brightness: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/IMG_0133.jpg)

High Brightness: ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%205%20Photos/IMG_0134.jpg)

## Conclusion

In this lab, we successfully used an Arduino microcontroller to control an LED, exploring both basic digital output and more advanced methods like pulse-width modulation (PWM). We experimented with using a photoresistor and a potentiometer to adjust the LED’s brightness, demonstrating how sensor inputs can be mapped to control outputs. The potentiometer provided direct manual control, while the photoresistor responded to changes in ambient light, showcasing real-time interaction between hardware components and code. Additionally, we used the map() function to scale sensor readings to appropriate PWM values, allowing smooth transitions in LED brightness. This lab reinforced key concepts such as analog-to-digital conversion, value mapping, and dynamic output control, building a strong foundation for integrating sensors and actuators in future projects.
