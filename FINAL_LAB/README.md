**FINAL Laboratory**
Working with Arduino, Python, and Web API Integration

**Course**
COSC 111 – Internet of Things

**Objective**
The objective of this laboratory activity is to understand and implement communication between an Arduino, a Python application, and a web-based API. This activity focuses on using a physical push button connected to an Arduino to trigger actions in a Python program, which then communicates with a remote server to control LED groups through HTTP requests.

**Description**
In this activity, a push button is connected to an Arduino and assigned to a specific group number. When the button is pressed, the Arduino sends the group number to a Python program through serial communication. The Arduino code includes a debounce mechanism to ensure reliable button press detection and prevent false triggers.

The Python program listens continuously to the serial port for incoming data from the Arduino. When a valid numeric group number is received, the Python program constructs an HTTP request and sends it to a web API endpoint responsible for toggling the LED state of the corresponding group. The program also validates the received data and displays status messages indicating successful or failed API responses.

This setup demonstrates key IoT concepts such as:

* Reading digital inputs from hardware (push button)
* Establishing serial communication between Arduino and Python
* Validating and processing incoming serial data
* Integrating IoT devices with web services using HTTP requests
* Triggering remote actions through API-based control

**Tools / Technologies Used**
Arduino Uno (or compatible board)
Arduino IDE
Push button
Breadboard
Jumper wires
Python 3.x
PySerial library
Requests library for HTTP communication
Web API server
USB cable for Arduino-PC connection

**Output**
Pressing the push button on the Arduino sends a group number to the Python program via serial communication. The Python program processes the received data and sends a request to the web API to toggle the LED state of the specified group. The console displays real-time messages indicating received events, API actions, and response status.

**Author**
John Oniel Thomas Araque

