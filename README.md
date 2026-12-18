# M32 Development Board

M32 is an open-source modular embedded-systems platform based on the **STM32F446RET6** microcontroller. It was designed and developed as part of the **UM-Embed** research project at the **University of Michigan-Dearborn**.
This project was sponsored by SURE 2026.

The platform consists of three custom printed circuit boards:

- **M32 Development Board** — Main STM32 microcontroller platform
- **M32 Sensor Shield** — Sensors, display, wireless communication, and user-interface features
- **M32 Motor Shield** — Dual DC-motor control and battery-voltage monitoring

![M32 project](Images/3.jpeg)

## Project Overview

The goal of the M32 platform is to provide an accessible and modular embedded-systems platform for education, research, robotics and prototyping.

The development board can operate independently or connect to the sensor and motor shields to create complete embedded systems for basically any application.

## M32 Development Board Features

- STM32F446RET6 ARM Cortex-M4 microcontroller
- Maximum clock frequency of 168 MHz
- Four-layer PCB
- USB-C power and USB communication
- USB Device Firmware Upgrade (DFU) programming
- Serial Wire Debug (SWD) programming and debugging
- 8 MHz external crystal oscillator
- User LED
- User and reset push buttons
- GPIO expansion headers
- ADC inputs
- PWM outputs
- UART communication
- I2C communication
- 3.3 V operating logic

## M32 Sensor Shield Features

- LSM6DSO inertial measurement unit
- TMP117 high-accuracy temperature sensor
- OLED display connection
- ESP8266 ESP-01/ESP-01S Wi-Fi module connection
- RGB status LED
- Buzzer
- Analog battery-voltage measurement
- I2C sensor communication
- UART wireless communication
- External interrupt connection from the IMU

## M32 Motor Shield Features

- DRV8212 H-bridge motor drivers
- Independent control of two brushed DC motors
- Bidirectional motor control
- PWM motor-speed control
- Electronic braking
- Motor-supply voltage monitoring
- Driver overcurrent protection
- Driver thermal-shutdown protection

## Repository Contents

This repository contains:

- Altium Designer schematic documents
- Altium Designer PCB-layout documents
- Altium Designer project files
- PCB Gerber and drill files
- Bill of materials and manufacturing files
- Board images and 3D renders
- M32 introductory documentation

## Hardware Files

The main Altium file types included in this repository are:

- `.PrjPcb` — Altium PCB project
- `.SchDoc` — Schematic document
- `.PcbDoc` — PCB-layout document
- `.zip` — PCB fabrication package

## Software Development

Example firmware for M32 can be developed using **PlatformIO**, **Visual Studio Code**, and the **STM32 Arduino framework**.

Example PlatformIO board configuration:

```ini
[env:genericSTM32F446RE]
platform = ststm32
board = genericSTM32F446RE
framework = arduino
monitor_speed = 115200

build_flags =
    -D PIO_FRAMEWORK_ARDUINO_ENABLE_CDC
    -D USBCON
```

## Programming Methods

The M32 development board supports:

- USB DFU programming through the USB-C connector
- SWD programming and debugging using an ST-Link programmer
- USB CDC serial communication

## Applications

The M32 platform can be used for anything microcontroller-related, such as:

- Embedded-systems;
- Control Systems;
- Robotics Projects, such as line-following or Sumo;
- Sensor-data acquisition;
- Wireless monitoring and control;
- Motor Drives;
- Microcontroller programming exercises;
- Research prototypes and Teaching;

## Project Status

The M32 development board, sensor shield, and motor shield are functional prototypes. The platform is under active development, so the hardware files and documentation may be updated from time to time.

Review the schematic, PCB layout, component ratings, and manufacturing files before fabricating or using the boards.

## Full Video from the begining to the end of SURE 2026

https://www.youtube.com/watch?v=gfOOoe_BwiQ

## Disclaimer

This project was independently developed for educational and research purposes as part of the UM-Embed project. It is not an official product of the University of Michigan-Dearborn.

The hardware is provided without any warranty. Users are responsible for reviewing the design and following appropriate electrical and laboratory safety procedures.

## License

Creative Commons License. Feel free to use it, but keep the credit to the authors.

## Authors

**Resul Ilmammedov**  
Electrical Engineering  
University of Michigan-Dearborn  
Resul Robotics

**Guilherme Vieira Hollweg, Ph.D.**  
Assistant Professor, ECE Dept  
University of Michigan-Dearborn  
https://sites.google.com/view/hollweg/
