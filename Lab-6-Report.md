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
Lab 6 - Sensing and Mobility
BAE 305
Page 4 of 5
Part 2- Move it
1. Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the
RedBoard, the Motor Driver, and the Motors as shown in Figure 3 (you do not need to
include 
<img width="398" height="344" alt="lab 6 part 2" src="https://github.com/user-attachments/assets/9aba7e4a-8fbb-49a1-bd9e-bc9c153c9a68" />
the sliding switch circuit).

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
Lab 6 - Sensing and Mobility
BAE 305
Page 5 of 5
5. Include the code from the distance sensor to make the motors stop when the distance
measured is less than 10cm. Demonstrate your code to the instructor
# Results & Discussion

## Results 
We were able to build a circuit that first was able to tell us a distance from the ultrasonic sensor. The we drove the motor in the directions: forward, backwards, left, and right at three different speeds: slow, medium, and fast. Finally, it was able to stop the motors when an object was sensed at 10 cm or less.
### Graphs



## Discussion

Part 1

* 4 a. What is the resolution of this sensing system?
     The smallest measurement we could obtain was 1.68 cm.

* 4 b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is.
     At 10 cm it was 10.22 cm. When attempting to move it 1 mm it went from 10.22 cm to 9.91 cm.  Therefore, our resolution collected was roughly 3.1mm

Part 2

* 3 What is the minimum speed number for the motors to move forward?
  The slowest speed we got the motors to engage at was 23.

# Conclusion

This was one of the first major coding labs. In this we became more familiar with the Arduino IDE platform and how to code in C++. It was a fun exercise in coupling the real-world engagement, the motors, to a basic UI for a more practical use in a larger system. The lab also gave us exposer to the ultrasonic sensor with its limitations in precision and resolution. 