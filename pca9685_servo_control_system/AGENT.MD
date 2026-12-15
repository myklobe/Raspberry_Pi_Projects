# PCA9685 Servo Control System

## Project Overview
A web-based control system for Raspberry Pi that allows users to control multiple servo motors via a visual slider interface. It uses the **PCA9685** PWM driver to manage high-precision pulse signals for numerous servos simultaneously.

## Core Features
- **Real-time Control**: Move servos instantly via a web browser.
- **Dynamic PWM Mapping**: Converts degrees (0–180°) into precise duty cycles for the PCA9685.
- **Flask Backend**: A lightweight Python web server to handle incoming requests from the UI.
- **Responsive UI**: A simple, mobile-friendly slider interface.

## Hardware Stack
- **Host**: Raspberry Pi (3, 4, 5, or Zero 2W)
- **PWM Driver**: PCA9685
- **Actuators**: Servo Motors (e.g., SG90, MG996R)
- **Power**: External 5V - 6V power supply (Minimum 2A recommended)

## Wiring Map
- **PCA9685 VCC**: Raspberry Pi 3.3V (Logic Power)
- **PCA9685 GND**: Raspberry Pi Ground (Common Ground)
- **PCA9685 SDA**: Raspberry Pi SDA (Pin 3)
- **PCA9685 SCL**: Raspberry Pi SCL (Pin 5)
- **PCA9685 V+**: External Power (+) - **DO NOT** power servos from the Pi!

## Project Structure
- `app.py`: Flask web server and logic for converting degrees to duty cycles.
- `pca9685_servo_control_system.py`: A standalone script for testing dual servo movement.
- `index.html`: The frontend web interface with sliders.
- `README.MD`: Detailed hardware requirements and wiring diagrams.
