## `ActorMonitor`: Trace what the actors are doing

**Text compliant with Leucine version 0.4.3**

### Introduction
The behavior in small actor systems is usually simple enough
to predict. However, as systems get larger, and have longer
run times, this is less the case. There are two main reasons
for the application designer to want to have more insight in
what is going on under the hood. The first, usually during
design and testing is detailed debug information. What
letters are send where, in which order etc. The second,
usually during operations is runtime information. Which
actors are very busy, maybe overloaded, how many messages
are processed, are there any messages lost etc. To obtain
this information the `ActorMonitor` is present.

Note: The `ActorMonitor` is still subject to design
changes. So check the Scala doc's for the latest
features.

### Basic usage.

The `ActorMonitor` is not an object, but an abstract class
you must override with your own implementation. Features
that you do not need can be implemented with empty methods.


### Sampling performance indicators

All actors and most actors aids provide some performance indicators
that are being sampled at regular intervals. For now, this value
is set at 5 seconds, and can be overridden in your `ActorMonitor`




### Tracing messages


### Example with `ActorMonitor`




$\textcolor{red}{\mbox{\scriptsize{}TO BE COMPLETED}}$
