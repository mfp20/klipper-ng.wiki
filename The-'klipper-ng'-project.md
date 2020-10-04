The project spawned from my need of a firmware for my custom DIY 3D printer.

From my perspective the best 3D Printer firmware around in 2019 was [Klipper by Kevin O'Connor](https://github.com/KevinOConnor/klipper); 
probably not the most mature one, but the best architecture for sure. A product of a brilliant mind.

Unfortunately my 3D printer is so weird that ... no firmware can exploit its "features". 
So I tried to mod the control software (made of a python host application and a C firmware) but at first glance was clear the code wouldn't stand my fast&furious butchering:
it was written incrementally, without a planning phase at the beginning, the result is pretty messy. It works good, but it's a hell to develop further. IMHO.

The more I was reading the code, the more there was the need to rewrite: python2->python3, replace obsolete libs with their modern counterparts, refactor code, and add the capability to control more complex robots.

Once writing, differences rapidly grown so much that my initial intentions to contribute back to Klipper were impossible to keep. 
I made a proposal to Klipper's author, to adopt this code base as Klipper v2; but thanks to his input ("avoid bike shredding!"), it's probably better to reach working status first, then optimize performance, and finally port all actual Klipper features; before disturbing Mr. K again.

That's why a new project is here; although I hope to be a temporary project, and it will be re-positioned somewhere in the Klipper's repo.

