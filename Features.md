More a wishlist than a features list. Click on the link (if any) to figure out the status of each feature.

## 1. Core features:

* Modular Python on top of C/C++ library: easily configured, modified and upgraded, without recompilation of the firmware; fast critical sections. [Details](#)
* Same C/C++ library on firmware and host: less error prone. [Details](#)
* Text file settings on host for easy configuring, EEPROM storage on device board for fast boot up. [Details](#)
* Interrupt based communications + interrupt based pin pulsing = fast even on a 16 MHz AVR. [Details](#)
* Optimized binary communication protocol (C library + Python bindings to support any other host software). [Details](#)
* Multiple boards syncronization. [Details](#)
* Pause/resume anytime. [Details](#)

## 2. Control board
* target hosts: any linux system with a USB port and python interpreter. [Details](#)
* target mcu boards:
  * simulinux: a linux console binary to simulate an MCU via a local socket file. [Details](#)
  * linux: any linux system with GPIOs (ex: rpi, odroid, ...). [Details](#)
  * generic328p: any atmel328p based board (ref: Arduino Nano). [Details](#)
  * melzi/sanguino: atmega644/atmega1284 3d printer based board. [Details](#)
  * mksgenl: atmega2560 based 3d printer board. [Details](#)
* Up to 8 steppers per board. [Details](#)
* Up to 16 ADC per board. [Details](#)
* PWM on any pin. [Details](#)

## 3. Printer hardware

### 3.1. Main hardware
* Complex topologies: multiple instruments per toolhead, multiple toolheads per carriage, multiple carriages per axis, multiple rails per carriage, multiple steppers per rail, multiple endstops per stepper. Multiple. [Details](#)
* Endstop support. Trigger reporting to the host software. [Details](#)
* Well-known, user defined, and generic, thermistor support. [Details](#)

### 3.2. Additional hardware
* LCD support. Parallel or I2C. Character-based and graphical (20×4 or 128×64). [Details](#)
* Clickencoder, key matrix and push buttons. [Details](#)
* SD Card support. [Details](#)
* LCD Menu system for standalone SD card printing of pre-buffered prints. [Details](#)
* Filament Width Sensor support. [Details](#)
* Filament Runout Sensor support. [Details](#)
* Servo support. [Details](#)

## 4. Printer features

### 4.1. Kinematics
* Cartesian. [Details](#)
* CoreXY and CoreXZ. [Details](#)
* Delta. [Details](#)
* SCARA. [Details](#)

### 4.2. Movement
* Look ahead. [Details](#)
* Acceleration. [Details](#)
* Path planning. [Details](#)
* Trajectory smoothing. [Details](#)

### 4.3. Temperature
* PID controlled temperatures. [Details](#)
* Interrupt-based continuous monitoring of temperatures. [Details](#)

### 4.4. GCODE
* Metric (mm) and imperial (inches) systems. [Details](#)
* Arc or Circle move support. [Details](#)
* Automatic conversion of normal G-CODE to non-planar printing G-CODE. [Details](#)

### 4.5. Misc
* Automatic bed leveling and screw compensation. [Details](#)
* Configurable emergency stop. [Details](#)
* Dry run: execute G-Code with extruder+heaters off. [Details](#)
* Nozzle pressure control. [Details](#)
* Ooze prevention system. [Details](#)
* Power consumption reporting and math. [Details](#)

