## Actors in general

### What are Actors

Actors are a programming model for concurrency and parallelism. They are a way of organizing and coordinating concurrent computations, where each actor represents a separate unit of execution. Each actor has its own mailbox for receiving messages, and can send messages to other actors. The mailbox is filled by messages from other actors, and managed by the framework. The user only needs to program the letter handling itself. The fundamental idea behind actors is that they are independent, isolated units of computation that communicate only through messages. This makes it easier to reason about concurrent programs, since each actor is responsible only for its own state and can only modify it through the messages it receives. This also isolates the programming logic completely from the underlying threading model, being it single or multiple threaded. 

### When to Use Actors

Actors can be used in a wide variety of situations where concurrency is required. For example, they can be used to implement concurrent web servers, distributed systems, or data processing pipelines. Actors are particularly useful in situations where there are many independent units of computation that need to communicate with each other. For example, in a distributed system, actors can be used to represent nodes in the system, each of which can send messages to other nodes. One of the key benefits of actors is that they are lightweight, so they can be created and destroyed quickly. This makes them well-suited for situations where there are many concurrent workers needed. Additionally, because actors communicate only through messages, they can be easily distributed across multiple machines in a network, making it easier to scale out a system.

### When to Use Other Concurrency Frameworks

While actors are a powerful concurrency model, there are situations where other concurrency frameworks might be more appropriate. For example, if you need fine-grained control over synchronization and shared state, then you might want to use a lower-level concurrency model like threads or locks. Additionally, if you need to perform CPU-bound computations, then you might want to use a parallel programming model.

### Conclusion

In summary, actors are a powerful concurrency model that can be used in a wide variety of situations where concurrency is required. They are particularly useful in situations where there are many independent units of computation that need to communicate with each other. However, there are situations where other concurrency frameworks might be more appropriate, depending on the specific requirements of the application.

## Actors in Leucine

Leucine is an actor framework with many of the properties described above. However, to keep the design simple, some choices were made. So you get many of the benefits of the larger frameworks out there, but not all. Let's review this one by one. 

### Features
* Leucine is typed actor system which implies the compiler can check if the letters can be handled by the actor. If not, the code will not compile. At the same time, if the letters are derived from a `sealed trait`, the compiler can also determine if all letters it promised to handle are actually handled. These properties combined can prohibit a lot of common mistakes.
* Depending on the platform, actors run on one or more threads. The user does not need to care, and neither race conditions nor deadlocks can occur, also long as the user takes a few precautions. To prohibit race conditions mutable state from the actor should never be exposed to the outside, and this also holds true for methods that manipulate internal states. Immutable values like configuration can be exposed just fine. If you make use of a `StateActor` the actor system hides all the mutable state for you, and the situation cannot even occur. Deadlocks can be prohibited if all method calls stay either within the actor, or are guaranteed to be purely functional. Never make use of `synchronized` in the call chain somewhere. And, may most importantly, messages must be completely immutable. 
* Actors are classes you define and later instantiate. Depending of the needs this actor can use a simple or more complex base class. The latter also come with a larger footprint, which may be a disadvantage for actors that are created and destroyed a lot. 
* All actors must have a name, which you can define or autogenerate. This name should be unique, if you want to keep track of the actors metrics. 
* In order to actually do something in an actor, it must receive a message (apart from some startup code perhaps). Messages, also called letters, instances of classes defined in the companion object of the actor (best practice). Often these are just wrappers around some other data. Since messages stay on one machine, sending is fast, for only the object reference needs to be send around. 
* Messages accepted by the actor are put into the mailbox and are processed in the order of arrival. However, in general it is not clear what that order is, so you code must be able the handle the messages independent thereof. If, for some reason, a letter cannot be handled at a certain moment, it can be stashed away for later processing. 
* There are two situations where there are guarantees about the order. The first arises when two actors just communicate between each other. When the first actor sends two messages after each other, they will be processed on the receiving actor in the same order. Note that messages from other actors may come in between though. And if the first actor sends the last messages via an other actor, it still may arrive before the former message. The other guarantee arises from the stash. If you decide to unstash, all messages from the stash will be presented in the order they where stashed, and before messages from other actors. The only message that may come in between are event messages (from timers or I/O), if you defined them.
* Actors can be told to stop directly. This can be done from the outside, and by anyone who holds a reference to the actor. The `stopDirect` call makes sure the actor completes the current message, and subsequently starts its teardown sequence. New messages are no longer accepted, and messages in the mailbox are ditched.  Once such a call is made the actor cannot be used any more. 
* Actors can also be asked to stop, but first finish whatever is in the mailbox or stash with `stopFinish`. New messages are no longer accepted. For the rest there is no difference between this and a direct stop. Usually this is the more 'controlled' way to stop an actor. 
* The message handler is catches exceptions being generated and directs them to a callback handler. In principle these can be ignored, and the actor proceeds to the next message. The state (if any) is unchanged. Errors on the other hand bubble up. If these need to be catched, custom code is needed.     
* Actor Termination also generate a callback, for example  when stopDirect() or stopFinish() are used. This is called before actor deactivation and guaranteed after the last message is processed. If there were any unprocessed letters in this actor at teardown these are reported. In case of a actorContext shutdown the termination callback is not called.
* There is a monitor mixin and separate class you can instantiate which enables you to get insight in the way the actors operate. This can be used to get insight in the inner working of your code for debugging or system supervision. This works by periodically sampling the actors and copy all their collected statistics. In its lightweight form you can monitor if the system is in good health, which may be useful for server systems that run continuously. With all functions enabled, it allows you to track every letter in the system, useful for debugging but to heavy for production operations.
* It runs on JVM, JS and Native. On the JVM it makes use of a thread pool to distribute the tasks. Blocking (short) in a thread is not strictly forbidden, but discouraged. On JS there is only thread on which everything is scheduled. Blocking direct stops all other activity, so this is not possible. On Native there is also the main thread only, so all code runs in a separate main loop for now. As soon as thread become available, this will be improved. Despite these differences, there are no seeable differences for the user. All features (like timers, waiting for I/O etc) run equally when on all platforms. So the Leuine and isolates you from their differences in treading implementation.

### Advanced features
The functionality of actors can be extended with mixin's. There are:
* `Family` mixin's, so you can set up a tree of actors that are accessible through their parents. There can be multiple family root's. An actor family has a
deterministic buildup and teardown sequence.
* `Stash` mixin, so you can put away a letter for handling later.
* `Timing` mixin, needed to send letters with a delay, and the possibility to asynchronously wait for an event to take place
* `Monitor` mixin and related class, which probes your actor at intervals, and generates an overview of the workings of the whole system. It enables you to see: the time spend in each actor, number of children or worker actors, the messages being send around etc.


### Limitations
 it is not possible to disperse actors over machine boundaries. Of course, the user may roll its own cross machine boundary messaging implementation. Also, Leucine provides only some guarantees about the message sequences. In particular, messages can enter the mailbox in any order, and the user must be able to handle that. 

[[/images/actors2.svg|Four actors with messages]]
