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

### Limitations
Leucine is an actor framework with many of the properties described above. However, to keep the design simple, it is not possible to disperse actors over machine boundaries. Of course, the user may roll its own cross machine boundary messaging implementation. Also, Leucine provides only some guarantees about the message sequences. In particular, messages can enter the mailbox in any order, and the user must be able to handle that. 

[[/images/actors2.svg|Four actors with messages]]
