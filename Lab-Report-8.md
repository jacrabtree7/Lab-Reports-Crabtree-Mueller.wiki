# Laboratory Report for Lab 8 of BAE305 Spring 2025
## Lab 8 - There's an App for That: App Development
- 4/1/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
This lab explores a simple and accessible method for developing mobile applications by creating a remote control for the SparkFun Robot car. Using MIT App Inventor, an intuitive and web-based development platform, we will design an application that allows wireless communication with the robot via Bluetooth. App Inventor was originally developed by Google to encourage beginner-friendly app development and is now maintained by MIT. By leveraging this tool, we can gain practical experience in mobile app creation while integrating Bluetooth technology to replace traditional wired connections. This lab will provide insight into both software development and hardware communication, demonstrating how mobile devices can interact with embedded systems in a seamless and user-friendly way.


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

Step 1: Assemble the robot pictured in photo 1 below. Use the code from Lab 7 input into Arduino IDE, check that the robot will complete commands such as forward and backward, sent via the communications port. Attach the battery pack on the bottom of the robot.

Photo 1:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/IMG_1309.jpeg)

Step 2: Open the App Inventor 2 online. Create a new project and within the designer section insert a button for communications, a label to display connection status, and a list picker for any robot movement or speed. Within connectivity, add a serial component and from sensors, add a clock.

Step 3: Switch to the blocks section and place the blocks shown in the photo 2 and photo 3. Build the app and use the QR code to install it on an Android OS with the MIT A2 Companion App. Connect the phone using a USB cable, and use the battery pack to power the breadboard.

Step 4: Connect the HC-05 Bluetooth Module as shown in the bluetooth circuit figure below. Modify the Arduino IDE code to receive data and save it, and upload the code to the Arduino.

figure for bluetooth circuit
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/figure2lab8.png)
Figure 1. HC-05 Wiring Diagram (http://exploreembedded.com/wiki/Setting_up_Bluetooth_HC-05_with_Arduino)

Step 5: Edit the previous app, using the designer section. Add a BluetoothClient from the connectivity section, in order to connect to the circuit via bluetooth. Add a listpicker from the user interface section, so we can select our bluetooth device. Add a label to show the status of the bluetooth connection. 

Step 6: Download the GetApiLevel file and import the extension, adding the file to the app as an object. Add a TinyDB object from the storage section. Go to the blocks section and add the blocks shown in photo 4 and photo 5. Test the code until it works.

![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/CRABMULE_copy.aia)
Link to .aia file

## Test Results

**Part 2 Code:**

Photo 2:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/IMG_1314.jpeg)

The program begins by initializing three global variables: BaudRate is set to "9600" for serial communication, OpenSer is a boolean variable that tracks whether the serial connection is open, and dataFromArduino stores incoming data from the Arduino, initialized as "0". When the Open_Ser button is clicked, the app initializes the serial communication using the specified baud rate and attempts to open the connection. If successful, the CommStatus background color is set to green, indicating an active connection. Additionally, a timer-driven function, ReadFromArduino, continuously checks for incoming data from the Arduino. If the serial connection is open, it reads the data, updates the dataFromArduino variable, and displays the received value in the LabelDataArduino text field. If the connection is lost, the app changes the background color of CommStatus to indicate disconnection.

Photo 3:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/IMG_1315.jpeg)

This code has a function that sets the list picker element to the given text string before the list picker is picked. These elements are what the user will see and be able to select when the click on the dropdown menu. Each string represents a different setting for the car, with the first letter representing direction and the second letter representing speed. For this section we did not use the Bluetooth function, so the lower block section can be ignored. However, for the block to the right, the Bluetooth call was originally replaced with a serial call. This function would then set the text of the list picker to the text selection from the user and then relay that text using serial communication.

**Part 3 Code**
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
This Arduino code enables a robot car to be controlled via serial commands, such as those sent from a Bluetooth-connected mobile app. The robot responds to user inputs specifying direction (f for forward, b for backward, r for right, and l for left) and speed (h for high, m for medium, and l for low). It processes these commands and adjusts motor speeds accordingly using PWM signals. A switch pin is used as a safety feature, preventing movement unless activated. The code provides a simple yet effective way to control the robot wirelessly. The code below was added in order to add Bluetooth functionality.

```cpp
#include <SoftwareSerial.h>
SoftwareSerial mySerial(2,3);
const byte numChars=16;
char recievedChars[numChars];
char tempChars[numChars];
char botDir[2] = {0};  // Char type variable for the direction of the robot
int botSpeed = 0;      // Stores the speed of the whole robot
boolean newData = false;

recvWithEndMarker();
if (newData == true)
{
    strcpy(tempChars, receivedChars);
    parseData();
    botDirection = botDir;
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDirection);
    Serial.println(motorSpeed);
}

void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
  
    while (Serial.available() > 0 && newData == false) {
        rc = Serial.read();
        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // Terminate the string
            ndx = 0;
            newData = true;
        }
    }
}

void parseData() {
    char * strtokIndx; 
    strtokIndx = strtok(tempChars, ","); // Get the first part of the string
    strcpy(botDir, strtokIndx);          // Copy it to botDir

    strtokIndx = strtok(NULL, ","); // Get the next part of the string
    botSpeed = atoi(strtokIndx);    // Convert to an integer
}
```
The first section defines key global variables for controlling the robot. The botDir array stores the robot's movement direction, while botSpeed holds its speed value. The boolean newData tracks whether fresh serial data has been received. These variables help process commands sent from the mobile app via Bluetooth. Inside the main loop, recvWithEndMarker() is called to check for new serial data. If data is received, it is copied into a temporary buffer and passed to parseData() for extraction. The robot's direction and speed are updated accordingly, and newData is reset. The updated values are then printed to the serial monitor for debugging. This ensures the robot processes only the latest commands. The recvWithEndMarker() function reads characters from the serial buffer until a newline character ('\n') signals the end of a command. It stores the characters in an array, ensuring proper message handling while preventing buffer overflows. Once a full command is received, newData is set to true. The parseData() function extracts movement instructions from the received command. It splits the string into two parts: botDir for direction and botSpeed for speed. The speed value is converted from a string to an integer for accurate control. This function ensures the robot can interpret and execute commands properly. This code was sourced from "https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/RobotSerialRC_BLU_Complete.ino"

Photo 4:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/figure8.png)

This App Inventor code facilitates Bluetooth connections, adjusting to Android API level variations. Initialization (Screen1.Initialize): It first checks the Android API level. For API 31 and above, it requests BluetoothConnect permission; for lower levels, it directly populates the Bluetooth device list. It also verifies if permissions were previously granted using TinyDB, populating the list if so. Permission Handling (Screen1.PermissionGranted): Upon granting BluetoothConnect, it proceeds to request BluetoothScan if needed. Subsequently, it updates the device list and stores the granted permission status in TinyDB. Connection (BluetoothPicker.AfterPicking): When a user selects a device from the list, it initiates a connection and updates a status label to "Connected" with a green background. This code was sourced from "Lab 8 - There is an App for That".

Photo 5:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/IMG_1315.jpeg)

This code was used with the code above and was supposed to send the text selection from the list picker to the Arduino. However, this did not work.

Photo 6:
![](https://github.com/jacrabtree7/Lab-Reports-Crabtree-Mueller/blob/main/Lab%20Reports/Lab%20report%208%20Photos/IMG_1310.jpeg)

This image shows our app working on the android phone.




## Discussion

Part 1 Discussion: The minimum speed to move the complete car is 60, which equivalates to about 36 rpm. 

## Conclusion
By completing this lab, we successfully developed a mobile app that enables remote control of the SparkFun Robot car using Bluetooth communication. This hands-on experience highlighted the ease of using MIT App Inventor for application development and demonstrated the practical applications of Bluetooth technology in wireless control systems. In addition to learning the fundamentals of mobile app development, we explored how Bluetooth modules can be integrated with embedded systems to create real-world applications. The knowledge gained from this lab serves as a foundation for future projects involving app-based interfaces, remote control mechanisms, and wireless communication in embedded systems.



