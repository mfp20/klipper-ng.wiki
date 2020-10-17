So, here we are: from my perspective, a 3D printer host application loosely based on the original Klippy (Klipper's host application) is the first natural application to work in pair with my general purpose firmware, as I need both!

This code base and Klippy's one are pretty far each other, but Klipper architecture's awesomeness is here too; the value added are my bugs.

For **more details about the past** start from this [issue on Klipper's tracker](https://github.com/KevinOConnor/klipper/issues/2683) 
and do the seahorse (walk backward the links in there!) or the salmon (swim up the text river using the links in there!).

For **more details about the future** instead, check [the roadmap in the wiki](https://github.com/mfp20/klipper-ng/wiki/Roadmap).

Original Klippy had all the kinematics written in C to make it faster, and wrapped using CFFI. The C support code was in a subfolder named 'chelper'. Klippy-ng doesn't have a printer-specific firmware (ie: a firmware that control 'steppers'); it relies on a general purpose MCU firmware (ie: a firmware that timely generates pulses on pins, without any knowledge about being controlling a stepper or something else on those pins) and because of this some more load is moved on the host computer. The backside of the medal is that latency may increase.
To balance this latency I created a C-written libknp (klipper-ng protocol library) that fill the gap between klippy and the general purpose firmware. In this way the extra load is C-based and the awesome speed of original Klipper will (hopefully) be a thing for Klipper-ng too.
