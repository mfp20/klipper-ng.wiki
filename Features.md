More a wishlist than a features list. Click on the link (if any) to figure out the status of each feature.

## 1. Core features:

* Modular Python on top of C/C++ library: easily configured, modified and upgraded, without recompilation of the firmware; fast critical sections.
* Same C/C++ library on firmware and host: less error prone.
* Text file settings on host for easy configuring, EEPROM storage on device board for fast boot up.
* Interrupt based communications + interrupt based pin pulsing = fast even on a 16 MHz AVR.
* Optimized binary communication protocol (C library + Python bindings to support any other host software).
* Multiple boards syncronization.
* Pause/resume anytime.

## 2. Control board:

* target hosts: any linux system with a USB port and python interpreter.
* target mcu boards:
  * simulinux: a linux console binary to simulate an MCU via a local socket file.
  * linux: any linux system with GPIOs (ex: rpi, odroid, ...).
  * generic328p: any atmel328p based board (ref: Arduino Nano).
  * melzi/sanguino: atmega644/atmega1284 3d printer based board.
  * mksgenl: atmega2560 based 3d printer board.
* Up to 8 steppers per board.
* Up to 16 ADC per board.
* PWM on any pin.

## 3. Printer hardware:

### 3.1. Main hardware:
* Complex topologies: multiple instruments per toolhead, multiple toolheads per carriage, multiple carriages per axis, multiple rails per carriage, multiple steppers per rail, multiple endstops per stepper. Multiple.
* Endstop support. Trigger reporting to the host software.
* Well-known, user defined, and generic, thermistor support.

### 3.2. Additional hardware:
* LCD support. Parallel or I2C. Character-based and graphical (20×4 or 128×64).
* Clickencoder, key matrix and push buttons.
* SD Card support.
* LCD Menu system for standalone SD card printing of pre-buffered prints.
* Filament Width Sensor support
* Filament Runout Sensor support
* Servo support

## 4. Printer features:

### 4.1. Kinematics support:
* Cartesian
* CoreXY and CoreXZ
* Delta
* SCARA

### 4.2. Movement support:
* Look ahead.
* Acceleration support.
* Path planning.
* Trajectory smoothing.

### 4.3. GCODE support:
* Metric (mm) and imperial (inches) systems.
* Arc or Circle move support.
* Automatic conversion of normal G-CODE to non-planar printing G-CODE.

### 4.4. Temperature support:
* PID controlled temperatures.
* Interrupt-based continuous monitoring of temperatures.

### 4.5. Misc support:
* Automatic bed leveling and screw compensation.
* Configurable emergency stop.
* Dry run: execute G-Code with extruder+heaters off.
* Nozzle pressure control.
* Ooze prevention system.
* Power consumption reporting and math.

