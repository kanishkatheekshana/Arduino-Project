# Smart Classroom Automation System

## Project Description
The Smart Classroom Automation System is an Arduino-based project designed to improve classroom safety, cleanliness, and convenience using smart technology.

This project includes an automatic dustbin, a fire detection and extinguishing system, and Bluetooth-controlled LED functionality.

## Main Features

- **Smart Dustbin:** Automatically opens when a hand is detected using an ultrasonic sensor.
- **Fire Detection System:** Detects fire using a flame sensor.
- **Automatic Fire Extinguisher:** Activates a water pump when fire is detected.
- **Bluetooth Control:** Controls an LED using a Bluetooth connection.
- **Automatic Operation:** Uses Arduino to control the connected components.

## Hardware Components

- Arduino Board
- Ultrasonic Sensor (HC-SR04)
- Flame Sensor
- Servo Motors (2)
- Bluetooth Module (HC-05)
- Relay Module
- Water Pump
- LED
- Jumper Wires
- Breadboard

## Software Requirements

- Arduino IDE
- Servo Library
- SoftwareSerial Library

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| Ultrasonic TRIG | 4 |
| Ultrasonic ECHO | 5 |
| Dustbin Servo | 6 |
| Fire Servo | 7 |
| Water Pump Relay | 8 |
| Flame Sensor | 9 |
| LED | 10 |
| Bluetooth RX | 2 |
| Bluetooth TX | 3 |

## How It Works

1. The ultrasonic sensor detects a hand near the dustbin.
2. The servo motor automatically opens the dustbin.
3. The dustbin closes automatically after 3 seconds.
4. The flame sensor detects fire.
5. When fire is detected, the water pump activates and the servo motor moves the nozzle.
6. Bluetooth allows users to control the LED.

## Installation

1. Download or clone this repository.
2. Open the `.ino` file using Arduino IDE.
3. Connect the required components to the Arduino board.
4. Select the correct Arduino board and COM port.
5. Upload the code to the Arduino.

## Project Goal

The main goal of this project is to develop a smart classroom environment by using Arduino and automation technology to improve safety, cleanliness, and convenience.

## Author
Developed as a University Project.

## License
This project is created for educational purposes.
