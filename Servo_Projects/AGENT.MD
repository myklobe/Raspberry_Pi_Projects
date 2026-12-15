# Raspberry Pi Servo Control System

## Project Overview
This repository contains a project for controlling servo motors from a Raspberry Pi. It includes both a simple command-line loop and a full web interface for network-based control.

## Project Versions
- **simple_servo_control.py**: A basic script that cycles a servo between 0, 90, and 180 degrees repeatedly until interrupted.
- **app.py**: A web-based application that hosts a local webpage. Users on the same network can access this page to control servo positions via a GUI.

## Hardware Stack
- **Microcontroller**: Raspberry Pi (3 B+ used in testing)
- **Actuators**: Basic 9g servos (with JR leads)
- **Components**: Breadboard, 330 ohm resistors, jumper wires.

## Wiring Configuration (Breadboard)
- **Servo 1**:
    - Brown Lead -> Ground Pin
    - Red Lead -> 5V Pin
    - Orange Lead -> GPIO 7 (BCM 4) via 330 ohm resistor
- **Servo 2**:
    - Brown Lead -> Ground Pin
    - Red Lead -> 5V Pin
    - Orange Lead -> GPIO 11 (BCM 11) via 330 ohm resistor

## Technical Details
- **Backend**: Python (Flask)
- **GPIO Control**: Python (gpiozero)
- **Network**: Locally hosted web server accessible on the network.
- **Environment**: Includes detailed setup instructions for SSH, RPi-Connect, and network share mounting (SMB).
