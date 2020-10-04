Currently there's not much to document. So I keep the wiki as a repository of markdown formatted notes for later use.

The code repo contains both a dumb firmware to be loaded on a small MCU (ex: Arduino Nano), and a host application to communicate with the MCU using a more powerful computer, glued together by a common communication protocol.

The firmware on boot will just init a console (ie: usually the first serial port) and wait for commands from the host. The host will send commands to be executed in the near future by the remote MCU. The idea is to run heavy computation on a powerful preemptive host, and exec tiny realtime tasks on the remote MCU. The more tasks can be scheduled in the future at once, the less problems will raise from latency in host-mcu communication.

Some more background:
1. [Klipper-ng project](https://github.com/mfp20/klipper-ng/wiki/The-'klipper-ng'-project), about the project itself.
2. [General purpose firmware](https://github.com/mfp20/klipper-ng/wiki/A-general-purpose-firmware), about the C/C++ firmware part.
3. [Firmata-based communication](https://github.com/mfp20/klipper-ng/wiki/Firmata-based-communication), about the Firmata communication protocol part.
4. [3D printer host application](https://github.com/mfp20/klipper-ng/wiki/3D-printer-host-application), about the Python host application part.

And foreground:

1. [Roadmap](https://github.com/mfp20/klipper-ng/wiki/Roadmap)

More love to the documentation as soon as I'll complete this roadmap.
