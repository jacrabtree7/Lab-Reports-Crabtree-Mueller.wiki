# Laboratory Report for Lab 9 of BAE305 Spring 2025
## Lab 9 - Take Control: The PID Feedback Controller
- 4/2/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
In this lab, we are going to implement a control system that allows a mobile robot to maintain a specified distance from a wall using an ultrasonic sensor and a PID controller. The robot will continuously measure its distance from the wall and adjust its motor speeds based on the calculated error between the measured and desired distances. We will use the Arduino PID library to manage this process, tuning the proportional, integral, and derivative gains to achieve stable and responsive control. Through this exercise, we aim to better understand how feedback control systems function and how PID controllers are applied in real-world engineering scenarios.

## Materials and Equipment

- Redboard
- Ultrasonic Sensro
- Two Motors
- Motor Driver
- Battery Pack

## Methods

Step 1: Open up Arduino IDE. Open the library manager and install the PID_v2 library.

Step 2: Open the code used in lab 8,  and include the library. Define setpoint, measurement, output, Kp, Ki, and Kd variables as type double. Create a PID instance. Initiate the PID, then run the PID. Input the setpoint, measurement, and output values to the serial port. Run the code to ensure the robot created in lab 8 and pictured in Photo 1 moves.

Photo 1:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/IMG_1309.jpeg)

Step 3: Now, input a function to make the robot move forward and backward depending on the distance away from an object. Use Kp, Ki, and Kd to tune the robot. Ensure smooth movement.

Step 4: Stop here. Cannot do Part 3 of the lab as it involves materials we do not have.



## Test Results
**Part 2 Code**
``` cpp
#include <PID_v2.h>; 

double output2 = 0; 

double setpoint = 20; 

double measurement = 0; 

double output = 10; 

double Kp = 20; 

double Ki = 10; 

double Kd = 0; 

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

 

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, REVERSE); 

 

void setup() 

{ 

  myPID.SetTunings(Kp, Ki, Kd); 

  myPID.SetMode(AUTOMATIC); 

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

  delay(1); 

 

  measurement = distance; 

  Serial.print("Distance: "); 

  Serial.println(distance);   

  myPID.Compute(); 

  Serial.print(setpoint); 

  Serial.print(" "); 

  Serial.print(measurement); 

  Serial.print(" "); 

  Serial.print(output); 

  Serial.print(" "); 

  delay(100); 

 

  output2 = map(output, 0, 255, -255, 255); 

    

 

    leftMotor(-output2); 

    rightMotor(-output2); 

  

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
The variable setpoint is defined as 20, representing the target distance in centimeters that the robot should maintain from the wall. The measurement variable holds the current distance measured by the ultrasonic sensor, and output stores the value calculated by the PID controller, which will later be used to set motor speed. The PID constants—Kp = 20, Ki = 10, and Kd = 0—are also defined, setting the proportional, integral, and derivative tuning parameters for the control loop.

A PID object named myPID is initialized using the measurement, output, and setpoint variables, along with the three tuning constants. The last parameter, REVERSE, tells the PID controller to invert the direction of control, so that the robot slows down as it gets closer to the wall. In setup(), the tuning parameters are applied with myPID.SetTunings(Kp, Ki, Kd), and the controller is set to run in automatic mode with myPID.SetMode(AUTOMATIC), enabling real-time PID computation.

The ultrasonic sensor is triggered inside the loop() function by sending a short HIGH pulse on trigPin, followed by listening for the echo on echoPin. The time duration of the echo is measured and converted into a distance in centimeters, which is then stored in the measurement variable. This value is printed to the serial monitor and passed into the PID controller when myPID.Compute() is called. The function uses the error between setpoint and measurement to update output, which represents the motor power needed to correct the robot’s position.

The output value is constrained and scaled to motor speed using constrain(output, -255, 255) to ensure it stays within the valid PWM range. This speed is applied to both motors using the leftMotor() and rightMotor() functions. These functions determine direction by checking the sign of motorSpeed, setting the appropriate digital pins for forward or backward motion, and using analogWrite() to set the PWM duty cycle. As a result, the robot adjusts its movement based on how far it is from the wall, using real-time sensor input and PID control





## Discussion

This lab provided practical insight into how PID controllers can be used to maintain a set distance in a real-time control system. We implemented a PID controller on an Arduino to adjust the speed of a robot based on distance measurements from an ultrasonic sensor. The measured distance was assigned to the measurement variable, and the controller calculated an output to reduce the error between this value and the setpoint. This output was scaled and applied to the motors as PWM signals, controlling both direction and speed.

We observed that the proportional term (Kp) gave fast response but caused overshooting when set too high. Adding an integral term (Ki) improved accuracy by correcting steady-state error, though too much caused oscillation. The derivative term (Kd) was not used, as the system had enough natural damping. The REVERSE control direction ensured that the robot slowed down as it approached the wall.

Overall, we learned how each PID component influences system behavior and how tuning these parameters affects stability and accuracy in a real-world control task.



## Conclusion
This lab successfully demonstrated how a PID controller can be used to manage a robot’s position relative to an object using feedback from an ultrasonic sensor. By tuning the proportional, integral, and derivative gains, the robot was able to maintain a steady distance from the wall with improved stability and responsiveness. This experiment highlighted the importance of feedback control in robotics and provided hands-on experience with one of the most common control strategies used in both academic and industrial settings.


