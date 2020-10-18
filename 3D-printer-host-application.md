So, here we are: from my perspective, a 3D printer host application loosely based on the original Klippy (Klipper's host application) is the first natural application to work in pair with my general purpose firmware, as I need both!

This code base and Klippy's one are pretty far from each other, but Klipper architecture's awesomeness is here too; the value added are my bugs.

To get **more details about the past** start from this [issue on Klipper's tracker](https://github.com/KevinOConnor/klipper/issues/2683) 
and do the seahorse (walk backward the links in there!) or the salmon (swim up the text river using the links in there!).

To get **more details about the future** instead, check [the roadmap in the wiki](https://github.com/mfp20/klipper-ng/wiki/Roadmap).

Original Klippy had all the kinematics written in C to make it faster, and wrapped using CFFI to inject C-code into Python. The C support code was in a subfolder named 'chelper'. Klippy-ng doesn't have a printer-specific firmware, ie: a firmware that control 'steppers' using specific logic; it relies on a general purpose MCU firmware instead, ie: a firmware that timely generates pulses on pins, without any knowledge about being controlling a stepper or something else. Because of this, the missing logic to go from 'pins' to 'steppers' must be somewhere else: some more load is moved to the host computer. The backside of the medal: latency between computing pulses and execute them may increase.

To overcome this added latency I tried to speed up things on the host side by moving more logic into the C part of klippy. I created a **C-written libknp (klipper-ng protocol library)** to fill the gap between klippy and the general purpose firmware.

Libknp is composed of 3 libraries: hal (hardware abstraction library), protocol (the midi/firmata derived communication protocol), printer (printer-specific logic). Printer will probably have sub-libraries too (ex: to change motion details, like acceleration for steppers).

All of the four libraries are pure-C and built as static objects (xxx.a) first, dynamic (xxx.so) python modules then; each of them have their versioning symbols. It should make the things easier to test/update/upgrade both the firmware on the MCU (klipper-ng) and the host application (klippy-ng). It should be way more dynamic than Klipper's 'extras' plugins system; as the C-code packed in a dynamic library can be loaded and unloaded at runtime without the need to restart the app (ex: to change acceleration model or stepper driver parameters): it is possible to pause the print, change the acceleration model (or set it to 'silent mode', or upgrade host/firmware) and resume the print.

This setup will also make the code (ie: firmware, hal and protocol) re-usable for different projects; and make easier to write advanced clients using different platforms, ex: to make an android GUI (or a Qt desktop GUI) to control the printer, instead of being limited to a python interpreter on a linux host to open a socket to hook Octoprint.

The python part instead have the primary goal to calculate the maximum amount of pulses per tick. The minimum pulse length of common stepper drivers is less than 2us (please correct me if I'm wrong). Considering an equivalent off-length (ie: silence between one pulse and the next one), we can have a maximum of 250 pulses per millisecond: Klippy-ng's primary work will be to read 1 GCODE command and calculate 250 pulses per stepper, for all the steppers, and deliver the needed instructions to the MCU, every 1ms. Plus the ancillary duties (temperature sensing and control; error detection, reporting and recovery; and so on). It's pretty similar to ... CD-ROM writing with an ancient CD-ROM burner: if the firmware buffer goes empty, the print will be underachieving (ie: slower than the desired speed) or fail.

Computationally speaking those are the needs, target, and the maximum theoretical speed. It shouldn't be a problem on modern SBCs (Rpi3+). Then real speed depends on the printer geometry, stepper's power, rails' and bearings quality, inertia, and other mechanical parameters.

Currently the code is pretty naive so performance won't shine. It is done on purpose. I still need to figure out some of the complexity involved; once the code will move the toolhead with correct timing, using the smallest hardware platform (ie: AVR), I'll have both the complete picture and the development tools in place (Makefile, CFFI, glue scripts, test scripts, and so on). Then I'll refactor the whole thing to make it as fast as I can. Hopefully some C/Python pro will step up to take the lead... 
