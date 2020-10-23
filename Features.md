More a wishlist than a features list. Click on the link (if any) to figure out the status of each feature.

#### Core features:
* Modular Python on top of C/C++ library: easily configured, modified and upgraded, without recompilation of the firmware; fast critical sections.
* Same C/C++ library on firmware and host: less error prone.
* Text file settings on host for easy configuring, EEPROM storage on device board for fast boot up.
* Interrupt based communications + interrupt based pin pulsing = fast even on a 16 MHz AVR.
* Optimized binary communication protocol (C library + Python bindings to support any other host software).
* Multiple boards syncronization.
* Pause/resume anytime.

#### Hardware support:
* Complex topologies: multiple instruments per toolhead, multiple toolheads per carriage, multiple carriages per axis, multiple rails per carriage, multiple steppers per rail, multiple endstops per stepper. Multiple.
* Endstop support. Trigger reporting to the host software.
* Well-known, user defined, and generic, thermistor support.
* Up to 8 steppers per board.
* Up to 16 ADC per board.
* PWM on any pin.

#### Kinematics support:
* Cartesian
* CoreXY and CoreXZ
* Delta
* SCARA

#### Movement support:
* Acceleration support.
* Path planning.
* Trajectory smoothing.
* Look ahead.

#### GCODE support:
* Metric (mm) and imperial (inches) systems.
* Arc or Circle move support.
* Automatic conversion of normal G-CODE to non-planar printing G-CODE.

#### Temperature support:
* PID controlled temperatures.
* Interrupt-based continuous monitoring of temperatures.

#### Misc support:
* Automatic bed leveling and screw compensation.
* Configurable emergency stop.
* Dry run: execute G-Code with extruder+heaters off.
* Nozzle pressure control.
* Ooze prevention system.
* Power consumption reporting and math.

#### Additional hardware support:
* LCD support. Parallel or I2C. Character-based and graphical (20×4 or 128×64).
* Clickencoder, key matrix and push buttons.
* SD Card support.
* LCD Menu system for standalone SD card printing of pre-buffered prints.
* Filament Width Sensor support
* Filament Runout Sensor support
* Servo support

#### Target hosts:
* any linux system with a USB port and python interpreter.

#### Target boards:
* simulinux: a linux console binary to simulate an MCU via a local socket file.
* linux: any linux system with GPIOs (ex: rpi, odroid, ...).
* generic328p: any atmel328p based board (ref: Arduino Nano).
* melzi/sanguino: atmega644/atmega644p/atmega1284p 3d printer based board.
* mksgenl: atmega2560 based 3d printer board.
* ...
