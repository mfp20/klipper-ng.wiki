Using two words only: *Exoheterogeneous computing* (sounds much better than *curdled mayo*). Just kidding.

One thing I didn't like of the original Klipper firmware was its specialization; it does good everything it needs to do. And only that thing.
IT engineering wise that's good. It's Unix, babe! And I don't use Systemd. But one of the (too many) ideas I've been working on in the past years is a general purpose firmware for my tiny MCUs all. RT-Linux existance docet: it tells about the wide need of a common embedded framework, something that crosses the single company's bounduaries.
And I'd like (*"I have a dream..."*) to learn it once and re-use that knowledge every time I'm in need of a firmware for whatever realtime control application my wicked brain is requesting to me from time to time. 

That ain't easy as I'm using everything from a Z80 to a modern AMD Threadripper, via ATTinys, ODROIDs, RPis, ATMegas, and Propellers.
The panorama is pretty complex, exciting and bleak at the same time: there are a quadzillion of projects that could be used but all somehow flawed. Have a look at RT-Linux difficulties in time.

First of all, an OS on a tiny MCU sounds like a bad idea; once you have 1 cpu cycle each 62.5ns (of ATMega@16MHz) instead of 1 cycle every dozen of femtoseconds (AMD Threadripper@4GHz+), and you need accountable realtime results for your PWMs, you MUST spare computing power, full stop. Same applies to memory and bandwith.
Just forget the luxury of big arrays of complex structures pointed by pointers of pointers to functions iterating on ... you can't do it. You simply don't have enough resources to do it, and do it in time.
Just to make an example: to assign the value to a 8-bit int on AVR costs 1 cpu cycle (62.5ns); and all the common stepper drivers have a minimum pulse-width around the 1-2us size, 
ie: you have a grand total of 32 cycles to spend every pulse, both to generate the pulses at the right time and to do everything else.
If you are thinking to strictly control your pulsing pins by calling a function (5 cycles, or 8 cycles for ISR+reti) to set the pin registers to 0/1 (1 cycle each pin), you are doing it wrong; as you might end up using 100% of your cpu time just to toggle the pins (and you still need to do other things: a serial port is cycle-expensive!).
Basically you are not doing it at all; or you must do it slow. That's why there is PWM-dedicated hw logic in MCUs. And that's why code efficency is mandatory, so C++ is unlikely to be the right tool, and produce the same outstanding printing performance proven by original Klipper's firmware is hard.

Second, some of my MCUs are more-than-obsolete (ex: Z80) or being EOL'ed soon (ex: AVRs arch out of gcc v11). Or too small (ATTiny) or too big (RPi) for a single OS to tame them all.

Third, some of those 'embedded OS' around the web are ... too complex to be small, or too simple to be big. Even the good ones (ex: FreeRTOS, RIOT, ... and so on) don't fit all my use cases or would require too much work to make them fit without wasting too much resources.

Forth, some guys developed meta-builders to compose the C++ classes according to the MCU selected from time to time. Notable an italian made embedded OS composed using its meta-builder before compilation.
Another one of those meta-builders is exploiting some new C++17 constructs; this tool uses a huge MCU database to assemble custom performance-optimised C++ classes containing all the individual MCU features, using specific MCU registers instead of the arduino slowboat upriver to avr-libc.
I've been playing with it but C++17 requires a modern gcc version (v9?): the most common in 2019 Linux distros was v5.4, or had to build it myself; and mandate this burden to other users as well.
On top of that some steps had to be done manually, and repeated for every update, to go from the class-builder to the C++ framework needed by your project. 
Moreover, it was primarly focused on AVRs, ie: an EOL'ed arch, and other archs had to be ported. And let's not talk about bugs and missing parts. I needed a faster path to 'working state', so I had to forget the comfortable C++ in favour of plain-C.

Finally, after a few years of frustration, I got something promising: I wrote myself a plain-C HAL to replace the one given with C++ [ConfigurableFirmata](https://github.com/firmata/ConfigurableFirmata).
The latter includes a scheduler suitable for tethered applications (ie: complexity on the host controller, realtime control on the tiny MCU), like the firmware included with Klipper.
This scheduler allows to schedule events in the future, in order to workaround some of the communication delays between the host and the tiny MCU. 
The modular architecture allows to easily replace this scheduler (and any other part) for different use cases. Once removed the arduinish mud in its HAL, it could fit the role.
Being C++ makes it too heavy for tiny MCUs with microseconds precision realtime needs; but it can be rewritten in plain-C at later stage to improve performance.
That bloody Arduino-thing instructed thounsands of developers to not care of computing constraints on tiny MCUs... [O tempora, O mores](https://en.wikipedia.org/wiki/O_tempora,_o_mores!)... 
