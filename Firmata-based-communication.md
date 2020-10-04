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
