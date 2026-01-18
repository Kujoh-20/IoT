**MIDTERM Laboratory**
Light Intensity Monitoring and LED Control Using Arduino and Serial Communication

**Course**
COSC 111 – Internet of Things

**Objective**
The objective of this laboratory activity is to understand and implement sensor-based control using Arduino and serial communication. This activity focuses on reading light intensity from a photoresistor, controlling LEDs based on brightness levels, and allowing user interaction through serial commands to switch between manual and automatic modes.

**Description**
In this activity, a photoresistor and three LEDs (Green, Yellow, and Red) are connected to an Arduino to create a light intensity monitoring system. The Arduino reads ambient light levels using the photoresistor and converts the sensor values into a percentage representation of brightness.

Based on the measured light intensity, the system automatically activates one of the three LEDs:

* Green LED indicates low light intensity
* Yellow LED indicates moderate light intensity
* Red LED indicates high light intensity

The system operates in two modes: **MANUAL** and **AUTOMATIC**, which can be controlled through serial commands sent from the computer. In MANUAL mode, users can adjust the light intensity threshold values using serial commands to control when the LEDs change state. In AUTOMATIC mode, the system resets the thresholds to default values and determines the environmental condition (Cloudy, Normal, or Bright Sunlight) based on the detected brightness.

The Arduino continuously sends real-time status updates to the Serial Monitor, displaying the current light intensity, active LED, operating mode, and environmental condition when in AUTOMATIC mode.

This setup demonstrates key IoT concepts such as:

* Reading analog inputs from sensors (photoresistor)
* Controlling digital outputs (LEDs)
* Establishing serial communication between microcontroller and computer
* Implementing manual and automatic control modes
* Real-time monitoring and system feedback

**Tools / Technologies Used**
Arduino Uno (or compatible board)
Arduino IDE
Photoresistor (LDR)
Red, Yellow, and Green LEDs
Resistors
Breadboard
Jumper wires
USB cable for Arduino-PC connection

**Output**
The system provides real-time monitoring of ambient light intensity through the Serial Monitor. LEDs automatically respond to changes in brightness, while users can switch between MANUAL and AUTOMATIC modes and adjust threshold values using serial commands. The current light level, active LED, system mode, and environment status are displayed continuously.

**Author**
John Oniel Thomas Araque

