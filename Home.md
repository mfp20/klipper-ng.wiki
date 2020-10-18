Currently there's not much to document. So I keep the wiki as a repository of markdown formatted notes for later use.

The code repo contains both a dumb firmware to be loaded on a small MCU (ex: Arduino Nano), and a host application to communicate with the MCU using a more powerful computer, glued together by a common communication protocol. The core business is well documented both on Klipper documentation and in some ancient forum threads at reprap.org: offloading the tiny MCUs from the heavy work (taking advantage of cores, FPUs and the other goodies on more capable processors), keep the MCUs in sync when they need to work together, and avoid to make a(nother) general purpose robotic toolkit.

The firmware on boot will just init a console (ie: usually the first serial port), wait for a partner to handshake, exchange some basic information about itself, and wait for commands from the host until its transistors are depleted (15000 years, approximatly). The host will send commands to be executed in the near future by the remote MCU. The idea is to run heavy computation on a powerful preemptive host, and exec tiny realtime tasks on the remote MCU. The more tasks can be scheduled in the future at once, the less problems will raise from latency in host-mcu communication.

The code is fully modular, the Makefile produces a ton of static libraries (hal+protocol+printer=libknp+main=firmware) before spitting out the final binaries (ie: MCU firmware named klipper-ng, some python binary modules and the host application named klippy-ng). If you have enough ram/rom on your board, you can easily add some task specific logic (ex: drive some LED strips) in your firmware.c file and get rid of the host computer.

Some more background:
1. [Klipper-ng project](https://github.com/mfp20/klipper-ng/wiki/The-'klipper-ng'-project), about the project itself.
2. [General purpose firmware](https://github.com/mfp20/klipper-ng/wiki/A-general-purpose-firmware), about the C/C++ firmware part.
3. [Firmata-based communication](https://github.com/mfp20/klipper-ng/wiki/Firmata-based-communication), about the Firmata communication protocol part.
4. [3D printer host application](https://github.com/mfp20/klipper-ng/wiki/3D-printer-host-application), about the Python host application part.

More love for the documentation as soon as I'll have completed this [roadmap](https://github.com/mfp20/klipper-ng/wiki/Roadmap).
