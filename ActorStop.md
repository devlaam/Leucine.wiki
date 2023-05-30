## `Actor.Stop`: Different ways to stop an actor


### Introduction

Starting an actor is very easy, just instantiate the class
that you derived from one of the actor types. Like
this:
```Scala
class MyActor(name: String) extends AcceptActor(MyActor,name) :
 ...

val myActor1 = MyActor("one")
val myActor2 = MyActor("two")
...
```
When the actor is created:
* it is automatically put in the `ActorGuard` or parent of a family if applicable,
* the monitor will start taking samples if `MonitorAid` is mixed in
* it will start by itself,
* you may directly send messages to it by `send`.

In short, it is 'fully functional' directly after its creation.
However, stopping an actor can be done in many different ways.

### How to stop an actor.
Although there are many ways an actor can stop, there is only one
call to do so. That is:
```Scala
/**
 * Stopping of an actor is organized in levels of severity. The lowest level (Direct) terminates directly, the
 * highest level never terminates. The latter is the default. Levels can always be decreased, increase is only
 * possible if the stop action was not yet initiated. Direct and Finish start immediately, and cannot be retracted. */
final def stop(way: Stop): Unit
```
This call is defined on the `Actor` type itself and can be used from the
inside and outside of an actor, at any moment. What actually happens
after this call depends on the stop value. `Stop` is an enumerated
type defined in the object `Actor` with the following fields:
```Scala
enum Stop extends EnumOrder[Stop] :
  /** Stop the actor asap, but complete the running letter. Subsequently stop all children likewise. Terminate afterwards. */
  case Direct
  /** The mailbox is finished, but no more letters are accepted. Subsequently finish all children likewise. Terminate afterwards. */
  case Finish
  /** Wait until all children have stopped, if present, and finish directly afterwards. */
  case Barren
  /** Wait until the actor and all children, if present, are silent for some time, then stop directly. */
  case Silent
  /** This actor may be terminated by the system if all other non final actors are terminated by themselves or the user. */
  case Final
  /** This actor never stops (initial state). */
  case Never
```
If you call `stop` from the outside, it is usually not completely clear which letter is processed,
but from the inside the difference is clear: `stop(Direct)` only completes the current message,
and then terminates, and `stop(Finish)` completes all message in the mailbox, and those on
the `Stash` if they are flushed in the mean time. Even timers that expire during this procedure
are handled. But new letters are not accepted. So the queue will eventually be depleted after
which the actor is terminated.
Likewise, if you call `stop(Finish)` from within an other actor, which is the sole source of letters
for this actor, you have deterministic control over what happens at the terminated actor: all
letters send before the call will be processed.

The `stop(Barren)` call comes in handy in families where you create a parent on the fly, just
for distributing work. After all worker children of the parent are done, the parent will
terminate itself automatically. If an actor has no children (or is not part of a family)
then this call acts like a `stop(Finish)`.

The `stop(Silent)` call can be used to ditch actors which are doing nothing. Sometimes
you want a service to be present, but free up its resources when no one makes use of
it, to recreate only when asked for. Note that this only works for an actor system
with termination polling by `ActorGuard.watch`. See
[Lifetime management of all actors](https://github.com/devlaam/Leucine/wiki/ActorGuard)
for more information.

The `stop(Final)` call is there for actors that only depend on other actors but have
no use on their own. A good example is the `Logger`. You want this service to be
around, as long as there is any other activity, but if there is none, this actor
should not keep the system from terminating as a whole. But since all other
activities are gone, who is there to stop the Logger. In this case this is done
by the `ActorGuard`, which stops all actors in `Final` stop mode.









$\textcolor{red}{\mbox{\scriptsize{}TO BE COMPLETED}}$
