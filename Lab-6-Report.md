Welcome to the BAE305-SP26-Lab5 wiki!
# Laboratory 6 - Moving with Purpose: Sensing and Motion
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 03/09/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak

# Introduction
The purpose of this laboratory exercise was to develop a basic robotic system capable of sensing obstacles and controlling motor movement to avoid collisions. This was accomplished using an HC-SR04 ultrasonic distance sensor, a motor driver (TB6612FNG), two DC motors, and a SparkFun RedBoard programmed through the Arduino IDE. The ultrasonic sensor measures the distance to nearby objects by emitting ultrasonic waves and measuring the time it takes for the signal to return.

During this lab, the ultrasonic sensor was first tested independently to measure distance and evaluate its resolution and precision. The system was then expanded by integrating a motor driver to control two motors. Finally, both systems were combined to develop an algorithm that stops the robot when an obstacle is detected within 10 cm.

The outcome was a functioning robotic control system that read distance data and automatically stopped the motor when an object was detected too close to the sensor.

# Methods/Tests

## Equipment Used
* Computer running Arduino IDE
* SparkFun Inventor’s Kit
* SparkFun RedBoard (Arduino compatible)
* HC-SR04 ultrasonic sensor
* TB6612FNG motor driver
* Two DC motors
* Breadboard and jumper wires

## Tasks
* Familiarize yourself with the use of an ultrasonic sensor in a distance-measuring
application.
* Understand the use of the Motor Driver and program an algorithm to control the
movement of two motors.
* Develop a program to prevent your robot from colliding with an object in front of it.

### Ultrasonic Sensor Setup

The HC-SR04 ultrasonic sensor was connected to the RedBoard to measure distance. The sensor works by sending ultrasonic pulses and measuring the time required for the signal to reflect off an object and return to the sensor. The travel time of the signal is used to calculate the distance between the sensor and the object.

> * Chart:

<img width="632" height="322" alt="Screenshot 2026-03-09 213811" src="https://github.com/user-attachments/assets/5d30d280-e456-4c21-9c31-c6fa694412ae" />

> * Diagram 1:

![IMG_8668](https://github.com/user-attachments/assets/9aa8071a-7c75-4728-966d-7b655619a02d)

### Motor Driver Setup

The TB6612FNG motor driver was used to control the speed and direction of the two motors. The motor driver acts as an H-Bridge, allowing the Arduino to control motors that require higher current than the microcontroller can supply directly.

> * Diagram 2:

![IMG_8669](https://github.com/user-attachments/assets/f7d52750-902a-4c9e-a7ae-50334c0991b8)

### Motor Speed Control

The motors were programmed to run at three different speeds using PWM signals.

> * Chart 2:

<img width="618" height="210" alt="Screenshot 2026-03-09 223340" src="https://github.com/user-attachments/assets/ac3cb9b2-74f8-4435-a5f9-9daa9aeff614" />

Commands were sent through the serial monitor to control motor movement.

The robot was tested for:
* forward movement
* turning left
* turning right
* backward movement

### Collision Avoidance Algorithm

The ultrasonic distance sensor was integrated with the motor control program to create a basic collision avoidance system.

The program continuously reads the distance measured by the ultrasonic sensor. If the measured distance is less than 10 cm, the motors immediately stop.

> * Pseudo Logic:

read distance

if distance < 10 cm

    stop motors

else

    continue moving

### Arduino Code - Original:

/* Lab Step 3 - Remote Control Robot (SparkFun Circuit 5B Modified)

Send commands through Serial Monitor to control BOTH motors with three different speeds.

Commands examples: f slow f med f fast b slow l med r fast stop

RIGHT motor (Motor A) AIN1 = 13 AIN2 = 12 PWMA = 11

LEFT motor (Motor B) BIN1 = 8 BIN2 = 9 PWMB = 10 */

// -------- MOTOR PIN DEFINITIONS --------

// Right motor (Motor A) const int AIN1 = 13; const int AIN2 = 12; const int PWMA = 11;

// Left motor (Motor B) const int BIN1 = 8; const int BIN2 = 9; const int PWMB = 10;

// Optional switch (move if using ultrasonic sensor) int switchPin = 7;

// Stores current speed value int currentSpeed = 0;

// ===================== SETUP ===================== void setup() { pinMode(switchPin, INPUT_PULLUP);

// Motor pins as outputs pinMode(AIN1, OUTPUT); pinMode(AIN2, OUTPUT); pinMode(PWMA, OUTPUT);

pinMode(BIN1, OUTPUT); pinMode(BIN2, OUTPUT); pinMode(PWMB, OUTPUT);

Serial.begin(9600);

Serial.println("Serial Motor Control Ready"); Serial.println("Commands:"); Serial.println("f slow | f med | f fast"); Serial.println("b slow | l med | r fast"); Serial.println("stop"); }

// ===================== LOOP ===================== void loop() { // change to digitalRead(switchPin)==LOW if using switch bool isOn = true;

if (!isOn) { stopMotors(); return; }

// Read serial input if (Serial.available()) { String line = Serial.readStringUntil('\n'); line.trim();

if (line.length() == 0) return;

handleCommand(line);
} }

// ===================== COMMAND HANDLER ===================== void handleCommand(String line) { line.toLowerCase();

if (line == "stop") { stopMotors(); Serial.println("Stopped"); return; }

int spaceIndex = line.indexOf(' '); if (spaceIndex == -1) { Serial.println("Use format: f slow"); return; }

String dir = line.substring(0, spaceIndex); String spd = line.substring(spaceIndex + 1); spd.trim();

int pwm = speedWordToPWM(spd);

if (pwm < 0) { Serial.println("Speed must be slow, med, or fast"); return; }

currentSpeed = pwm;

if (dir == "f") { rightMotor(currentSpeed); leftMotor(currentSpeed); Serial.println("Forward"); } else if (dir == "b") { rightMotor(-currentSpeed); leftMotor(-currentSpeed); Serial.println("Backward"); } else if (dir == "l") { rightMotor(currentSpeed); leftMotor(-currentSpeed); Serial.println("Left Turn"); } else if (dir == "r") { rightMotor(-currentSpeed); leftMotor(currentSpeed); Serial.println("Right Turn"); } else { Serial.println("Direction must be f, b, l, or r"); } }

// ===================== SPEED SETTINGS ===================== int speedWordToPWM(String spd) { if (spd == "slow") return 90; if (spd == "med") return 170; if (spd == "fast") return 255;

return -1; }

// ===================== MOTOR FUNCTIONS ===================== void stopMotors() { rightMotor(0); leftMotor(0); }

void rightMotor(int motorSpeed) { if (motorSpeed > 0) { digitalWrite(AIN1, HIGH); digitalWrite(AIN2, LOW); } else if (motorSpeed < 0) { digitalWrite(AIN1, LOW); digitalWrite(AIN2, HIGH); } else { digitalWrite(AIN1, LOW); digitalWrite(AIN2, LOW); }

analogWrite(PWMA, abs(motorSpeed)); }

void leftMotor(int motorSpeed) { if (motorSpeed > 0) { digitalWrite(BIN1, HIGH); digitalWrite(BIN2, LOW); } else if (motorSpeed < 0) { digitalWrite(BIN1, LOW); digitalWrite(BIN2, HIGH); } else { digitalWrite(BIN1, LOW); digitalWrite(BIN2, LOW); }

analogWrite(PWMB, abs(motorSpeed)); }

Also can be found within the Code tab for this repository for Lab 6.

## Procedures

1. Connect the ultrasonic sensor HC-SR04 as shown in Figure 2.
<img width="338" height="107" alt="lab 6 part 1" src="https://github.com/user-attachments/assets/3c6af9e1-8720-4fa4-b645-9d8e4a032fa0" />

2. Connect the RedBoard to the computer and start the Arduino IDE on the computer.
3. Program an algorithm to read the distance from the sensor and send the value over serial
communications. You can use the instructions in
https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-
7cabe1 for guidance.
4. Use the ruler provided to test your algorithm.
a. What is the resolution of this sensing system?
b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is.
Figure 2. Connection of the HC-SR04 Ultrasonic Sensor to the RedBoard
(https://learn.sparkfun.com/tutorial/sparkfun-inventors-kit-experiment-guide---v40/circuit-3b-
distance-sensor)

Part 2- Move it
1. Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the
RedBoard, the Motor Driver, and the Motors, as shown in Figure 3 (you do not need to
include the sliding switch circuit)

<img width="398" height="344" alt="lab 6 part 2" src="https://github.com/user-attachments/assets/9aba7e4a-8fbb-49a1-bd9e-bc9c153c9a68" />

2. Use the code shown in https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-
experiment-guide---v40/circuit-5b-remote-controlled-robot to test the wiring of the motors
making sure both motors move correctly.
3. Use the code from step 2 for guidance and modify it such that you can send commands via
serial port to move both motors with at least 3 different speeds (slow, medium, fast).
Document all code.
Questions: What is the minimum speed number for the motors to move forward?

4. Test the program by making the motors move as if the robot were turning right, turning left,
and going backward at any speed.
Figure 3. Two Motor Connection (https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---
v40/circuit-5b-remote-controlled-robot)

5. Include the code from the distance sensor to make the motors stop when the distance
measured is less than 10cm. Demonstrate your code to the instructor

# Results & Discussion

## Results 

### Distance Sensor Testing

Distance measurements were tested using a ruler.

> * Chart 3:
<img width="690" height="251" alt="Screenshot 2026-03-09 224411" src="https://github.com/user-attachments/assets/e59e686e-62c3-4fe9-bf47-38ea6c1412fa" />

The sensor readings closely matched the measured distances.

### Motor Testing

The motors responded correctly to serial commands.

> * Chart 4: 

<img width="645" height="256" alt="Screenshot 2026-03-09 225222" src="https://github.com/user-attachments/assets/82f68697-e5c9-40ed-ad00-f6a203c87a46" />

Minimum speed required for motor movement:

~60 PWM

Below this value, the motors did not rotate due to insufficient torque.

### Obstacle Detection Test

The robot successfully stopped when an object was placed within 10 cm of the ultrasonic sensor.

> * Chart 5: 

<img width="657" height="147" alt="Screenshot 2026-03-09 225354" src="https://github.com/user-attachments/assets/9c94f9c2-15f2-4c6e-b239-7d07d31e20be" />

## Discussion

Part 1
4a. What is the resolution of this sensing system?

The smallest change in distance measurement observed during testing was approximately 1.68 cm. This represents the smallest detectable change in the sensor reading under our experimental conditions. The resolution of the system is influenced by the timing accuracy of the ultrasonic pulse measurement and the processing resolution of the Arduino microcontroller.

4b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

At a measured distance of 10 cm, the ultrasonic sensor returned a reading of 10.22 cm. When the obstacle was moved approximately 1 mm closer, the measured distance changed to 9.91 cm.

This indicates that the sensor did not respond to the exact 1 mm movement but instead changed by approximately 0.31 cm (3.1 mm). Therefore, the practical measurement precision of the sensor in our setup was approximately 3 mm, meaning the system cannot reliably detect changes smaller than this range.

Part 2
3. What is the minimum speed number for the motors to move forward?

The minimum PWM speed value required for the motors to begin rotating was 23. Values lower than this were insufficient to overcome the static friction and internal resistance of the motors, so the motors did not move. Once the PWM signal reached approximately 23, the motors began rotating and were able to move the robot forward.

### Collision Avoidance Implementation

The ultrasonic distance sensor was integrated into the motor control program so that the robot would automatically stop when an object was detected within 10 cm. The program continuously reads the distance measurement from the ultrasonic sensor. If the measured distance is less than 10 cm, the program immediately stops both motors to prevent a collision.

Example logic used in the program:

if(distance < 10){

    stopMotors();

}

This demonstrates how sensor input can be used to control actuator behavior, allowing the robot to respond to its environment in real time.
### Arduino Code – Annotated
/* 
Lab Step 3 - Remote Control Robot (SparkFun Circuit 5B Modified)

This program allows a user to control a two-motor robot using commands 
typed into the Arduino Serial Monitor. The commands specify both 
direction and speed of movement.

Example commands:
f slow   -> move forward slowly
b med    -> move backward at medium speed
l fast   -> turn left quickly
r slow   -> turn right slowly
stop     -> stop both motors

Motor driver used: TB6612FNG H-Bridge
This driver allows the Arduino to control motor direction and speed
while supplying the higher current required by the motors.
*/


// -------- MOTOR PIN DEFINITIONS --------

// These pins control Motor A (right motor)
const int AIN1 = 13;     // Direction control pin 1
const int AIN2 = 12;     // Direction control pin 2
const int PWMA = 11;     // PWM pin controlling motor speed

// These pins control Motor B (left motor)
const int BIN1 = 8;      // Direction control pin 1
const int BIN2 = 9;      // Direction control pin 2
const int PWMB = 10;     // PWM pin controlling motor speed

// Optional physical switch input (not used in this version)
int switchPin = 7;


// Stores the most recently selected speed value
// This value corresponds to the PWM duty cycle sent to the motor
int currentSpeed = 0;



// ===================== SETUP =====================
void setup() {

  // Configure the optional switch pin with pull-up resistor
  pinMode(switchPin, INPUT_PULLUP);

  // Configure all motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  // Begin serial communication with computer
  Serial.begin(9600);

  // Display instructions in Serial Monitor
  Serial.println("Serial Motor Control Ready");
  Serial.println("Commands:");
  Serial.println("f slow | f med | f fast");
  Serial.println("b slow | l med | r fast");
  Serial.println("stop");
}



// ===================== LOOP =====================
void loop() {
  // This variable would normally check a hardware switch
  // Here it is forced TRUE so the robot always accepts commands
  bool isOn = true;
  // If robot is turned off, stop motors
  if (!isOn) {
    stopMotors();
    return;
  }
  // Check if the user typed a command in the serial monitor
  if (Serial.available()) {
    // Read the full command line entered by the user
    String line = Serial.readStringUntil('\n');
    // Remove whitespace characters
    line.trim();

    if (line.length() == 0) return;

    // Send the command string to the handler function
    handleCommand(line);
  }
}



// ===================== COMMAND HANDLER =====================
void handleCommand(String line) {

  // Convert command to lowercase to avoid case errors
  line.toLowerCase();

  // If command is "stop", stop both motors
  if (line == "stop") {
    stopMotors();
    Serial.println("Stopped");
    return;
  }

  // Find the space between direction and speed
  int spaceIndex = line.indexOf(' ');

  // If format is incorrect, notify the user
  if (spaceIndex == -1) {
    Serial.println("Use format: f slow");
    return;
  }

  // Extract direction command
  String dir = line.substring(0, spaceIndex);

  // Extract speed command
  String spd = line.substring(spaceIndex + 1);
  spd.trim();

  // Convert the speed word into a PWM value
  int pwm = speedWordToPWM(spd);

  if (pwm < 0) {
    Serial.println("Speed must be slow, med, or fast");
    return;
  }

  // Store speed value
  currentSpeed = pwm;


  // Apply direction logic
  // Forward = both motors rotate forward
  if (dir == "f") {
    rightMotor(currentSpeed);
    leftMotor(currentSpeed);
    Serial.println("Forward");
  }

  // Backward = both motors rotate reverse
  else if (dir == "b") {
    rightMotor(-currentSpeed);
    leftMotor(-currentSpeed);
    Serial.println("Backward");
  }

  // Left turn = right motor forward, left motor backward
  else if (dir == "l") {
    rightMotor(currentSpeed);
    leftMotor(-currentSpeed);
    Serial.println("Left Turn");
  }

  // Right turn = left motor forward, right motor backward
  else if (dir == "r") {
    rightMotor(-currentSpeed);
    leftMotor(currentSpeed);
    Serial.println("Right Turn");
  }

  else {
    Serial.println("Direction must be f, b, l, or r");
  }
}



// ===================== SPEED SETTINGS =====================

/*
This function converts a text speed command into a PWM value.

PWM (Pulse Width Modulation) controls motor speed by rapidly 
switching power on and off. The duty cycle determines the 
average voltage delivered to the motor.

Range:
0   = motor off
255 = maximum motor speed
*/

int speedWordToPWM(String spd) {

  if (spd == "slow") return 90;
  if (spd == "med") return 170;
  if (spd == "fast") return 255;

  return -1;
}



// ===================== MOTOR FUNCTIONS =====================

/*
Stops both motors by setting PWM to zero and disabling direction pins.
*/
void stopMotors() {
  rightMotor(0);
  leftMotor(0);
}



/*
Controls the RIGHT motor.

Direction is controlled by the two H-bridge input pins:
HIGH/LOW  -> forward
LOW/HIGH  -> reverse
LOW/LOW   -> stop

Speed is controlled by PWM.
*/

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

  // Apply PWM speed
  analogWrite(PWMA, abs(motorSpeed));
}



/*
Controls the LEFT motor using the same logic as the right motor.
*/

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

# Conclusion

This laboratory exercise demonstrated how sensors and actuators can be integrated to create a basic robotic control system. An HC-SR04 ultrasonic sensor was used to measure distance and detect obstacles, while a motor driver allowed control of two motors through the Arduino RedBoard.

By combining these components, a collision-avoidance algorithm was successfully developed. The robot was able to measure distance, process sensor data, and automatically stop when an obstacle was detected within 10 cm.

This lab illustrated how sensing and mobility systems work together in robotics applications. These concepts are fundamental in modern autonomous systems such as self-driving vehicles, mobile robots, and industrial automation.