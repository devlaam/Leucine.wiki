## `ProcessAid`: Reading letters with partial functions.

**Text compliant with Leucine version 0.7.x**

### Introduction
In Leucine messages are handled through the `receive` method, where `letter`,`sender`
and `state` are processed at once. So this is a normal function, which returns a `Unit`
or an `State` type. The idea is that all state is captured in the
`state: State` that is returned. In Akka untyped however, we have the concept of
handling the letters through partial functions. Which particular partial function
will be called is internally kept by the actor and thus is part of the state. One can
switch between the different partial function implementations with the method `become`.

If you are migrating code from Akka to Leucine, or if you just like the particular
approach with partial functions, you can activate this as well with a `Process` mixin.
Which, that depends on the actor used, due to their different type signatures. To each
(viable) actor type a `Process` mixin exists, with the not so creative names:
`WideProcess`, `AcceptProcess`, `SelectProcess` and `RestrictProcess`.

### Using partial functions
When a `Process` mixin used, the `receive` method is no longer available, and the
default method to be called is a partial function named `process` with the signature
(exact signature depends on the actor type used, in this text we will use the `RestrictActor`,
if not stated otherwise):
```Scala
protected def process[Sender <: Accept]: Process[Sender]
```
where
```Scala
protected type Process[Sender <: Accept] = PartialFunction[(Letter[Sender],Sender),Receive]
```
so this can be implemented with something like:
```Scala
protected def process[Sender <: Accept]: Process[Sender] =
  case (letter: MyActor.Start, sender: OtherActor) => ...
  case (letter: MyActor.Loop,  _) => ...
  case (letter: MyActor.Stop,  _) => ...
```
One thing to keep in mind is that the compiler is not able to help you check
if all cases have been implemented. And sometimes you may not even want that, for
example if you distribute them between the different partial functions. If
a letter is not handled by the partial function it is automatically catched by
the `unmatched` method. Per default this implies it is registered as an unreadable
letter by the `ActorGuard`, and the state (if any) is left unchanged. Note that this
is contrary to the normal behavior with `receive`, where not processing a message is a
bug, causing an exception. But you may override the implementation of `unmatched`
to force an other behavior.

Let us assume you have three partial functions defined `process`, `looping` and
`teardown`. Now you can switch between them using `Process.Replace` or
`Process.Push`. The processes are internally kept on a stack (FILO) which
is never depleted, meaning that the `process` method is always present.
Changes become active when the next message is processed, and the switch
may happen at any moment of the message processing, but not in an other
thread (or `Future`!). For example:
```Scala
protected def process[Sender <: Accept]: Process[Sender] =
  case (letter: MyActor.Start, sender: OtherActor) =>
    ... // Some instructions
    /* Now move to the looping partial function handler. */
    switch(new Process.Push { def process[Sender <: Accept] = looping } )
  case (letter: MyActor.Loop,  _) =>
    ... // Some instructions
    /* Now move to the process partial function handler again  */
    switch(Process.Pop())
  case (letter: MyActor.Stop,  _) =>
    /* call the teardown handler  */
    switch(new Process.Replace { def process[Sender <: Accept] = teardown } )
```
the syntax presented here is obligatory, for Scala did not support
inferred polymorphic function types (this has changed since
[Scala version 3.4](https://github.com/scala/scala3/pull/17548) ... stay tuned for an improvement),
thus we pass the generic function via a
newly created object. The following options are available:
```Scala
/**
 * Action to replace the current process by a new one. If this is the first 'new' process
 * calling this is equivalent to a Process.Push, if not, the last process is removed.
 * Define the new process as an apply method (precise signature depends on actor type): */
switch(new Process.Replace { def process[Sender <: Accept] = newProcess } )
/**
 * Action to add a new process on top of the current process. Define the new process
 * as an apply method (precise signature depends on actor type): */
switch(new Process.Push { def process[Sender <: Accept] = newProcess } )
/**
 * Removes the current process from the process stack, so the one before becomes the current
 * one. If this action removes the last process, the initial process will be restored. You
 * may remove more processes at once. If you remove more processes than are available on the
 * stack, this is equivalent to a Process.Clear. For n <= 0  no action is taken. Without
 * parameter, n is assumed to be 1.  Use it like: */
switch(Process.Pop(2))
/**
 * Remove just enough processes from the stack to keep n processes left. If there are already
 * n or less processes present, no action is taken. if n <= 0, this is equivalent to a
 * Process.Clear. Example of use: */
switch(Process.Keep(2))
/**
 * Removes all processes from the stack and restores the initial process as the current one: */
switch(Process.Clear())
```

### Ping Pong with ProcessAid
At the [`WideActor`](https://github.com/devlaam/Leucine/wiki/WideActor) page we discussed the
transition from the Ping Pong example from Akka to Leucine. Here we present the same, but now
we keep the partial functions in tact. This makes the transition a little easier.
The steps are equal as well, except for the the partial functions which can be kept, and
is replaced by the instruction to mixin `ProcessAid`:

1. Derive all letters from `Actor.Letter[Actor]`
2. Define companion objects for each actor.
3. Derive all actors from `WideActor`
4. Mixin `RestrictProcess` and rewrite the `become` calls.


The `PingActor` can now become Stateless again (meaning we have not defined an
explicit `State`, internally there is the state of the active `process` of course),
and we get:
```Scala
class PingActor extends RestrictActor(PingActor), RestrictProcess :

  /* It is good custom to give each partial function a descriptive name
   * otherwise every method is called process somehow ;) */
  def process[Sender <: Accept]: Process[Sender] = waitForStart

  def waitForStart[Sender <: Accept]: Process[Sender] =
    case (PingActor.Start, source: PongActor) =>
      println("Ping received Start")
      source ! PongActor.Ping
      switch(new Process.Replace { def process[Sender <: Accept] = waitForPong } )

  def waitForPong[Sender <: Accept]: Process[Sender] =
    case (PingActor.Pong, source: PongActor) =>
      println("Ping received Pong")
      source ! PongActor.Ping
      switch(new Process.Replace { def process[Sender <: Accept] = waitForStop } )

  def waitForStop[Sender <: Accept]: Process[Sender] =
    case (PingActor.Stop, source: Anonymous) =>
      println("Ping received Stop")
      stop(Actor.Stop.Direct)

object PingActor extends RestrictDefine, Stateless :
  type Accept = PongActor | Anonymous
  sealed trait Letter[Sender <: Accept] extends Actor.Letter[Sender]
  case object Pong  extends Letter[PongActor]
  case object Start extends Letter[PongActor]
  case object Stop  extends Letter[Anonymous]
```
The complete application can been seen
[here in Scastie](https://scastie.scala-lang.org/devlaam/mFXyFOzlSdu5uyzwCw4KFw).

