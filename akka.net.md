
***
* https://getakka.net/
* https://en.wikipedia.org/wiki/Actor_model
***
The actor model adopts the philosophy that **everything is an actor**. This is **similar to the everything is an object** philosophy used by some object-oriented programming languages.

An actor is a **computational entity** that, in response to a message it receives, can concurrently:

1. **send** a finite (constrained by bounds) number of messages to other actors;
1. create a finite number of **new actors**;
1. **designate the behavior** to be used for the next message it receives.

Electronic mail (e-mail) can be modeled as an Actor system. Accounts are modeled as Actors and email addresses as Actor addresses.

Actors are objects that **do not operate on the same content that changes** (mutable states) and **communicate with each other via messages** (message passing).  As the result, the actor model eliminates many of the headaches that programmers face when solving the concurrency issues involving millions of senders and receivers of messages. [how-twitter-is-scaling](https://waimingmok.wordpress.com/2009/06/27/how-twitter-is-scaling/)

***
1. Objects can only guarantee encapsulation (protection of invariants) in the face of single-threaded access, **multi-thread execution almost always leads to corrupted internal state**. Every invariant can be violated by having two contending threads in the same code segment.
1. While **locks** seem to be the natural remedy to uphold encapsulation with multiple threads, in practice they are **inefficient and easily lead to deadlocks** in any application of real-world scale.
1. **Locks work locally**, attempts to make them distributed exist, but offer limited potential for scaling out.

***
