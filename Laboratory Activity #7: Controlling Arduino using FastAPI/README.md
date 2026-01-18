**Laboratory Activity #7**
Bidirectional LED Control Using Arduino, Python, and FastAPI

**Course**
COSC 111 – Internet of Things

**Objective**
The objective of this laboratory activity is to understand and implement bidirectional control between an Arduino, a Python-based web API, and physical hardware components. This activity focuses on controlling LEDs using both physical push buttons and HTTP requests through a FastAPI server, demonstrating real-time interaction between hardware, software, and web services.

**Description**
In this activity, three LEDs (Red, Green, and Blue) and three push buttons are connected to an Arduino. Each LED can be controlled either by pressing its corresponding physical button or by sending commands from a FastAPI-based Python web server through serial communication.

The Arduino code continuously monitors the state of the push buttons and toggles the corresponding LED when a button is pressed. At the same time, the Arduino listens for serial commands sent by the Python FastAPI application. These commands allow individual LEDs to be toggled, turned ON, or turned OFF remotely.

The Python program uses FastAPI to expose RESTful API endpoints that accept HTTP GET requests. When an API endpoint is accessed, the FastAPI server sends specific single-character commands to the Arduino via serial communication. These commands control the LEDs by toggling them individually or switching all LEDs ON or OFF. The system ensures input validation by allowing only single-character commands to be processed by the Arduino.

This setup demonstrates key IoT concepts such as:

* Reading digital inputs from hardware (push buttons)
* Controlling digital outputs (LEDs)
* Establishing serial communication between Arduino and Python
* Creating RESTful web APIs using FastAPI
* Integrating hardware devices with web-based services
* Implementing bidirectional and multi-interface control systems

**Tools / Technologies Used**
Arduino Uno (or compatible board)
Arduino IDE
Red, Green, and Blue LEDs
Push buttons
Resistors
Breadboard
Jumper wires
Python 3.x
PySerial library
FastAPI framework
Uvicorn server
USB cable for Arduino-PC connection

**Output**
The system allows real-time LED control through multiple interfaces. Pressing the physical buttons on the Arduino toggles the corresponding LEDs instantly. Sending HTTP requests to the FastAPI endpoints remotely controls the LEDs by turning them ON, OFF, or toggling individual colors. The Arduino provides serial feedback for valid and invalid commands, ensuring reliable and synchronized hardware-software operation.

**Author**
John Oniel Thomas Araque

