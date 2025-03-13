# Laboratory Report for Lab 6 of BAE305 Spring 2025
## Lab 6 - Moving with Purpose: Sense and Sensibility
- 3/5/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary

This lab explores using ultrasonic sensors with Arduino to create a collision-avoidance system. Ultrasonic sensors measure distance by emitting sound waves and timing how long it takes for the echo to return. We examined how Arduino processes sensor signals and used an H-Bridge to control the motors, adjusting both speed and direction. By combining these components, we aimed to develop a circuit capable of detecting and avoiding obstacles autonomously. This project helped us understand how sensors and actuators work together to enable real-time decision-making in robots.

## Materials and Equipment

- Computer running Arduino IDE
- Arduino 
- Two Motors
- Motor Controller
- Ultrasonic Sensor

## Methods

Step 1: Connect the ultrasonic sensor as shown in the Part 1 schematic. 

Part 1 Schematic : ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%206%20Photos/figure1.png)
Part 1 Schematic Source : "https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-3b-distance-sensor"

Step 2: Open the Arduino IDE and connect the breadboard. Modify the program for the sensor on the Arduino website to read the distance from the sensor and display it. Use the ruler to test the program by moving an object to check the precision.

Source: https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1

Step 3: Build the circuit pictured in Part 2 schematic and connect it to the computer. 

Part 2 Schematic : ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%206%20Photos/figure2.png)
Part 2 Schematic Source : "https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot"

Step 4: Copy the remote-controlled robot code from the Arduino website into the Arduino IDE program. Modify the code to move the motors at 3 different speeds. Also, make the motors move forward, backward, left, and right. 

Source: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot

Step 5: Using the code from the previous step, program the motors to stop when the distance sensor measures an object less than 10 cm away.

Photo : ![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20Report%206%20Photos/IMG_4252.JPG)
This is the part 2 set up.

## Test Results

**Part 1 Code:**

```cpp
const int trigPin = 11; 

const int echoPin = 12; 

 

float duration, distance; 

 

void setup() { 

  pinMode(trigPin, OUTPUT); 

  pinMode(echoPin, INPUT); 

  Serial.begin(9600); 

} 

 

void loop() { 

  digitalWrite(trigPin, LOW); 

  delayMicroseconds(2); 

  digitalWrite(trigPin, HIGH); 

  delayMicroseconds(10); 

  digitalWrite(trigPin, LOW); 

 

  duration = pulseIn(echoPin, HIGH); 

  distance = (duration*.0343)/2; 

  Serial.print("Distance: "); 

  Serial.println(distance); 

  delay(100); 

} 
```

This code is designed to measure distance using an ultrasonic sensor with an Arduino. In the setup() function, two pins are defined: the trigPin (pin 11) is set as an output to trigger the ultrasonic pulse, and the echoPin (pin 12) is set as an input to receive the reflected pulse. The Serial.begin(9600) command initializes the serial communication, allowing the distance data to be sent to the Serial Monitor. Within the loop() function, the code triggers the ultrasonic sensor by first setting the trigPin to LOW for 2 microseconds (digitalWrite(trigPin, LOW); delayMicroseconds(2);) to ensure any previous pulses are cleared. It then briefly sets the trigPin to HIGH for 10 microseconds (digitalWrite(trigPin, HIGH); delayMicroseconds(10);) to send the pulse. After this, the trigPin is set back to LOW. Next, the code uses the pulseIn() function to measure the duration of the pulse received at the echoPin (duration = pulseIn(echoPin, HIGH);). This function records how long it takes for the reflected pulse to return. The duration is then used to calculate the distance to the object using the formula distance = (duration * 0.0343) / 2;. The constant 0.0343 represents the speed of sound in centimeters per microsecond, and the division by 2 accounts for the round-trip travel of the pulse. Finally, the calculated distance is printed to the Serial Monitor with Serial.print() and Serial.println() every 100 milliseconds (delay(100);). This allows for continuous monitoring of the distance in real-time. This structure enables the Arduino to continuously measure the distance to objects and output the results, making it suitable for various applications like obstacle detection or navigation systems. Code sourced from "https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1".

**Part 2 Code:**

```cpp
const int AIN1 = 13;
const int AIN2 = 12;
const int PWMA = 11;

const int PWMB = 10;
const int BIN2 = 9;
const int BIN1 = 8;

int switchPin = 7;

const int driveTime = 20;
const int turnTime = 8;

String botDirection;
String distance;

void setup() {
  pinMode(switchPin, INPUT_PULLUP);

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);

  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

void loop() {
  if (digitalRead(7) == LOW) {
    if (Serial.available() > 0) {
      botDirection = Serial.readStringUntil(' ');
      distance = Serial.readStringUntil(' ');

      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f") {
        rightMotor(200);
        leftMotor(200);
        delay(driveTime * distance.toInt());
        rightMotor(0);
        leftMotor(0);
      } 
      else if (botDirection == "b") {
        rightMotor(-200);
        leftMotor(-200);
        delay(driveTime * distance.toInt());
        rightMotor(0);
        leftMotor(0);
      } 
      else if (botDirection == "r") {
        rightMotor(-200);
        leftMotor(255);
        delay(turnTime * distance.toInt());
        rightMotor(0);
        leftMotor(0);
      } 
      else if (botDirection == "l") {
        rightMotor(255);
        leftMotor(-200);
        delay(turnTime * distance.toInt());
        rightMotor(0);
        leftMotor(0);
      }
    }
  } 
  else {
    rightMotor(0);
    leftMotor(0);
  }
}

void rightMotor(int motorSpeed) {
  if (motorSpeed > 0) {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  } 
  else if (motorSpeed < 0) {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  } 
  else {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, abs(motorSpeed));
}

void leftMotor(int motorSpeed) {
  if (motorSpeed > 0) {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  } 
  else if (motorSpeed < 0) {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  } 
  else {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, abs(motorSpeed));
}
```
The code starts by defining the pins used to control the motors and the switch. The right motor is controlled using pins 13, 12, and 11, while the left motor uses pins 10, 9, and 8. There is also a switch connected to pin 7, which is used to turn the robot on and off. These pin assignments allow the Arduino to send signals to the motor driver, determining the direction and speed of each motor. Two constants, driveTime and turnTime, are set to control how long the motors should run to achieve a certain movement. driveTime represents the number of milliseconds needed to move the robot one inch, while turnTime specifies the time needed to turn one degree. These values can be adjusted depending on factors like motor mounting, surface friction, and power fluctuations, ensuring more accurate movements. In the setup() function, the switch pin is configured as an input with a pull-up resistor, so the robot can detect whether the switch is flipped on or off. The motor control pins are set as outputs. Serial communication is initialized at a baud rate of 9600, allowing the robot to receive commands from a computer. The user is prompted to enter a direction and distance via the serial monitor, with examples provided for clarity. The loop() function continuously checks the state of the switch. If the switch is on (LOW due to the pull-up configuration), the robot listens for serial input. When a command is detected, it reads the direction and distance values. The robot then moves according to the user’s instructions — forward, backward, left, or right — running the motors for a time calculated by multiplying the distance or angle by the relevant time constant. If the switch is off, both motors are stopped. The rightMotor() and leftMotor() functions control the movement of the motors. Each function sets the motor direction by adjusting two control pins — one pin is set HIGH and the other LOW for forward motion, and the reverse for backward motion. If the speed value is zero, both pins are set LOW, stopping the motor. The motor speed is then adjusted using PWM (Pulse Width Modulation) by writing an analog value to the speed control pins (PWMA and PWMB). Code sourced from "https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot".

   
**Part 3 Code:**
```cpp
const int AIN1 = 13;
const int AIN2 = 12;
const int PWMA = 11;

const int PWMB = 10;
const int BIN2 = 9;
const int BIN1 = 8;

int switchPin = 7;

const int driveTime = 20;

const int turnTime = 8;

String botDirection;
String speed;

void setup() {
  pinMode(switchPin, INPUT_PULLUP);

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);

  Serial.println("Enter a direction followed by a speed setting.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f l");
}

void loop() {
  if (digitalRead(7) == LOW) {
    if (Serial.available() > 0) {
      botDirection = Serial.readStringUntil(' ');
      speed = Serial.readStringUntil('\n');

      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);

      if (botDirection == "f") {
        if (speed == "h") {
          rightMotor(255);
          leftMotor(255);
        }
        else if (speed == "m") {
          rightMotor(175);
          leftMotor(175);
        }
        else if (speed == "l") {
          rightMotor(50);
          leftMotor(50);
        }
      } 
      else if (botDirection == "b") {
        if (speed == "h") {
          rightMotor(-255);
          leftMotor(-255);
        }
        else if (speed == "m") {
          rightMotor(-175);
          leftMotor(-175);
        }
        else if (speed == "l") {
          rightMotor(-50);
          leftMotor(-50);
        }
      } 
      else if (botDirection == "r") {
        if (speed == "h") {
          rightMotor(-255);
          leftMotor(200);
        }
        else if (speed == "m") {
          rightMotor(-175);
          leftMotor(150);
        }
        else if (speed == "l") {
          rightMotor(-50);
          leftMotor(20);
        }
      } 
      else if (botDirection == "l") {
        if (speed == "h") {
          rightMotor(200);
          leftMotor(-255);
        }
        else if (speed == "m") {
          rightMotor(150);
          leftMotor(-175);
        }
        else if (speed == "l") {
          rightMotor(30);
          leftMotor(-50);
        }
      } 
      else {
        rightMotor(0);
        leftMotor(0);
      }
    }
  } 
  else {
    rightMotor(0);
    leftMotor(0);
  }
}

void rightMotor(int motorSpeed) {
  if (motorSpeed > 0) {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  } 
  else if (motorSpeed < 0) {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  } 
  else {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, abs(motorSpeed));
}

void leftMotor(int motorSpeed) {
  if (motorSpeed > 0) {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  } 
  else if (motorSpeed < 0) {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  } 
  else {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, abs(motorSpeed));
}
```

This code is the exact same as the code in part 2 except the string "distance" has been replaced with "speed" and the speed of the motors is controlled using a different method. The motor speed is not controlled by using the if, else if, else if conditional statement within the already existing conditional statement for direction. To further explain the function "speed = Serial.readStringUntil('\n');" is used to set the string "speed" to h, m, or l, corresponding to high, medium, and low. Then the if, else if, else if statement is used to set the motor speed to the correct value by calling the left and right motor functions.


**Part 4 Code:**
```cpp

const int AIN1 = 13;
const int AIN2 = 12;
const int PWMA = 11;

const int PWMB = 10;
const int BIN2 = 9;
const int BIN1 = 8;

int switchPin = 7;

const int driveTime = 20;

const int turnTime = 8;
const int trigPin = 6;
const int echoPin = 7;

float duration, distance;

String botDirection;
String speed;

void setup()
{
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(switchPin, INPUT_PULLUP);

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);

  Serial.println("Enter a direction followed by a speed setting.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f l");
}

void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration * .0343) / 2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);

  if (distance > 10)
  {
    if (Serial.available() > 0)
    {
      botDirection = Serial.readStringUntil(' ');
      speed = Serial.readStringUntil('\n');

      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);

      if (botDirection == "f")
      {
        if (speed == "h")
        {
          rightMotor(255);
          leftMotor(255);
        }
        else if (speed == "m")
        {
          rightMotor(175);
          leftMotor(175);
        }
        else if (speed == "l")
        {
          rightMotor(50);
          leftMotor(50);
        }
      }
      else if (botDirection == "b")
      {
        if (speed == "h")
        {
          rightMotor(-255);
          leftMotor(-255);
        }
        else if (speed == "m")
        {
          rightMotor(-175);
          leftMotor(-175);
        }
        else if (speed == "l")
        {
          rightMotor(-50);
          leftMotor(-50);
        }
      }
      else if (botDirection == "r")
      {
        if (speed == "h")
        {
          rightMotor(-255);
          leftMotor(200);
        }
        else if (speed == "m")
        {
          rightMotor(-175);
          leftMotor(150);
        }
        else if (speed == "l")
        {
          rightMotor(-50);
          leftMotor(20);
        }
      }
      else if (botDirection == "l")
      {
        if (speed == "h")
        {
          rightMotor(200);
          leftMotor(-255);
        }
        else if (speed == "m")
        {
          rightMotor(150);
          leftMotor(-175);
        }
        else if (speed == "l")
        {
          rightMotor(30);
          leftMotor(-50);
        }
      }
      else
      {
        rightMotor(0);
        leftMotor(0);
      }
    }
  }
  else
  {
    rightMotor(0);
    leftMotor(0);
  }
}

void rightMotor(int motorSpeed)
{
  if (motorSpeed > 0)
  {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  }
  else if (motorSpeed < 0)
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  }
  else
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, abs(motorSpeed));
}

void leftMotor(int motorSpeed)
{
  if (motorSpeed > 0)
  {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  }
  else if (motorSpeed < 0)
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  }
  else
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, abs(motorSpeed));
}
```

This code is the same as part 3, except for the code from part 1 has been added. The addition of the part 1 allows for the distance to read by the sonar as explained in the explanation for the part 1 code. The only other change is that the condition for the parent statement driving the motors has been changed to "distance > 10". This means that the motors will only spin if the ultrasonic sensor detects a distance greater than 10 cm. If the distance were to drop below 10 cm, the motors would stop due to the else condition.

## Discussion

Part 1 Discussion a: The resolution of the system was 0.01 cm.

Part 1 Discussion b: We were able to get the sonar to reliably detect differences of 1 millimeters.

Part 2 Discussion a : We found the minimum pwm signal for the motor to spin to be 25. This correlates to a speed of roughly 15 rpm.

## Conclusion

This lab provided hands-on experience in building a circuit that can avoid collisions using ultrasonic sensors and motor control. We successfully connected the sensor data to the motor system, allowing the circuit to detect obstacles and change direction according to user inputs. The project reinforced our understanding of sensor integration and motor control within a robotic system. It also demonstrated the importance of real-time feedback and processing for autonomous navigation in robotics.