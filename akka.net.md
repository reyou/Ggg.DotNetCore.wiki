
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
![](https://getakka.net/images/serialized_timeline_invariants.png)

In summary, this is what happens when an actor receives a message:

1. The actor adds the message to the end of a queue.
1. If the actor was not scheduled for execution, it is marked as ready to execute.
1. A (hidden) scheduler entity takes the actor and starts executing it.
1. Actor picks the message from the front of the queue.
1. Actor modifies internal state, sends messages to other actors.
1. The actor is unscheduled.

To accomplish this behavior, actors have:

* A Mailbox (the queue where messages end up).
* A Behavior (the state of the actor, internal variables etc.).
* Messages (pieces of data representing a signal, similar to method calls and their parameters).
* An Execution Environment (the machinery that takes actors that have messages to react to and invokes their message handling code).
* An Address.

Messages are put into so-called Mailboxes of Actors. The Behavior of the actor describes how the actor responds to messages (like sending more messages and/or changing state).   
**An Execution Environment orchestrates a pool of threads to drive all these actions completely transparently**.

### Top Level Architecture

![](https://getakka.net/images/actor_top_tree.png)

***
Stopping an actor can be done by calling `Context.Stop(actorRef)`. **It is considered a bad practice to stop arbitrary actors this way.** The recommended pattern is to call `Context.Stop(self)` inside an actor to stop itself, usually as a response to some user defined stop message or when the actor is done with its job.

The actor API exposes many lifecycle hooks that the actor implementation can override.   
**The most commonly used are `PreStart()` and `PostStop()`**.

1. `PreStart()` is invoked after the actor has started but before it processes its first message.
1. `PostStop()` is invoked just before the actor stops. **No messages are processed after this point**.

***

















