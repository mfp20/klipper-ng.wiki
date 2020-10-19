Another thing I didn't like of Klipper original firmware was the custom communication protocol.

I didn't evaluate its performance or other technical details; my simple assumption is: we people are living in the post-communication era, 
when every single and all inches of the communication dimension have been explored, 
it's simply impossible to not have a protocol already standardized, evaluated, exploited, somewhere, by someone, before. 
Just dig in IETF RFC archive, you'll find plenty. Then there are a few thounsands more archives to dig in. 
Why the hell to make, use, and spread any new proprietary protocol? Do you speak Esperanto?

By coincidence I've spotted Firmata and found pretty smart to use the MIDI protocol as a reference: 
MIDI is mature and computationally-cheap (dates back to 1981! 1MHz MCUs were a dream!); sound applications have similar latency (strict) requirements, sound equipment and cables have been manhandled by beafy workers for ages, 
the amount of Firmata-projects seen around let me think there have been a decent amount of interest and adoption, 
and ConfigurableFirmata was an easy drop in Firmata implementation readily available on Github. 

So I adopted Firmata too. Blindly, to spare time.

Soon after dropping in ConfigurableFirmata I realized the project seems abandoned or alike, and the protocol was a bit messy.
So I refactored the protocol itself to make it a bit more tidy, named just 'protocol' and set the version number to 3.0 (as it isn't Firmata compatible any more, but still keeps the MIDI mimic). Currently it includes all the Firmata published features but using completely different event codes; and a CRC8 byte at the end of evey event message, to make life easier to DIYers. At the same time I wrote my implementation in pure C in order to avoid the extra load C++ usually adds.

This doesn't mean that the protocol management will be 'lighter'. Actually it looks already 'heavier'. But the extra load is because of its added resiliency (and my poor skills); not because of toolchain overhead. In any case, if I can pack enough tasks in the scheduler, the protocol can be slow. Given the sub-millisecond work being wise enough (ie: use TIMERs not CPU!), the real battle is on the RAM front.
