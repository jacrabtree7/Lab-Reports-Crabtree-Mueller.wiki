# Laboratory Report for Lab 8 of BAE305 Spring 2025
## Lab 8 - There's an App for That: App Development
- 4/1/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary



## Materials and Equipment

- Computer running Arduino IDE
- Arduino & Breadboard
- Two Motors
- Motor Controller
- Ultrasonic Sensor
- Battery Pack
- Android OS able to run MIT AI2 Companion
- HC-05 Bluetooth UART Module
- Cable for Android to Breadboard

## Methods

Step 1: 



Step 2: 



Step 3: 



Step 4:  



Step 5: 



## Test Results

**Part 1 Code:**

```
```

This code is designed to measure distance using an ultrasonic sensor with an Arduino. In the setup() function, two pins are defined: the trigPin (pin 11) is set as an output to trigger the ultrasonic pulse, and the echoPin (pin 12) is set as an input to receive the reflected pulse. The Serial.begin(9600) command initializes the serial communication, allowing the distance data to be sent to the Serial Monitor. Within the loop() function, the code triggers the ultrasonic sensor by first setting the trigPin to LOW for 2 microseconds (digitalWrite(trigPin, LOW); delayMicroseconds(2);) to ensure any previous pulses are cleared. It then briefly sets the trigPin to HIGH for 10 microseconds (digitalWrite(trigPin, HIGH); delayMicroseconds(10);) to send the pulse. After this, the trigPin is set back to LOW. Next, the code uses the pulseIn() function to measure the duration of the pulse received at the echoPin (duration = pulseIn(echoPin, HIGH);). This function records how long it takes for the reflected pulse to return. The duration is then used to calculate the distance to the object using the formula distance = (duration * 0.0343) / 2;. The constant 0.0343 represents the speed of sound in centimeters per microsecond, and the division by 2 accounts for the round-trip travel of the pulse. Finally, the calculated distance is printed to the Serial Monitor with Serial.print() and Serial.println() every 100 milliseconds (delay(100);). This allows for continuous monitoring of the distance in real-time. This structure enables the Arduino to continuously measure the distance to objects and output the results, making it suitable for various applications like obstacle detection or navigation systems. Code sourced from "https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1".


## Discussion

Part 1 Discussion: The minimum speed to move the complete car is 60, which equivalates to about 36 rpm. 

## Conclusion


