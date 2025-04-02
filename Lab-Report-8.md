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

**Part 3 Code:**

```cpp
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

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

  mySerial.begin(9600);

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

  if (distance > 1)
  { 
    recvWithEndMarker();
    if (newData == true)
    {
      strcpy(tempChars, receivedChars);
      parseData();
      botDirection = botDir;
      speed = botSpeed;
      newData = false;
      //Serial.println(botDirection);
      //Serial.println(motorSpeed);
      //botDirection = Serial.readStringUntil(' ');
      //speed = Serial.readStringUntil('\n');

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
          rightMotor(60);
          leftMotor(60);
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
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    //botSpeed = atoi(strtokIndx);     // Use this line for sending sepeed as an integer

}
```

This code is designed to measure distance using an ultrasonic sensor with an Arduino. In the setup() function, two pins are defined: the trigPin (pin 11) is set as an output to trigger the ultrasonic pulse, and the echoPin (pin 12) is set as an input to receive the reflected pulse. The Serial.begin(9600) command initializes the serial communication, allowing the distance data to be sent to the Serial Monitor. Within the loop() function, the code triggers the ultrasonic sensor by first setting the trigPin to LOW for 2 microseconds (digitalWrite(trigPin, LOW); delayMicroseconds(2);) to ensure any previous pulses are cleared. It then briefly sets the trigPin to HIGH for 10 microseconds (digitalWrite(trigPin, HIGH); delayMicroseconds(10);) to send the pulse. After this, the trigPin is set back to LOW. Next, the code uses the pulseIn() function to measure the duration of the pulse received at the echoPin (duration = pulseIn(echoPin, HIGH);). This function records how long it takes for the reflected pulse to return. The duration is then used to calculate the distance to the object using the formula distance = (duration * 0.0343) / 2;. The constant 0.0343 represents the speed of sound in centimeters per microsecond, and the division by 2 accounts for the round-trip travel of the pulse. Finally, the calculated distance is printed to the Serial Monitor with Serial.print() and Serial.println() every 100 milliseconds (delay(100);). This allows for continuous monitoring of the distance in real-time. This structure enables the Arduino to continuously measure the distance to objects and output the results, making it suitable for various applications like obstacle detection or navigation systems. Code sourced from "https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1".


## Discussion

Part 1 Discussion: The minimum speed to move the complete car is 60, which equivalates to about 36 rpm. 

## Conclusion


