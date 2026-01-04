## `AcceptActor`: Receiving your letters from anyone.

**Text compliant with Leucine version 0.5.x**

### Basic ingredients.
To get an actor system running, the minimal requirements are:

* an instance of the Actor itself,
* letters that can be send to the actor,
* the Actor Context on which the actors run.

Of course, this can be dressed with more bells and whistles, but for the start, this will do.
The actor itself minimally consists of:

* a class definition that extends one of the base classes, here we use `AcceptActor`,
* a `receive` method in that class in which you handle the incoming letters
* a companion object definition, that holds the letters that the actor can receive
* some code outside the actor, that sends the first messages.

So let us look at such a minimal example.

### Example: A simple Logger.

A logger is a good first example of a service you might need in your system.
Obviously, any other part of your application should be able to send messages
to the logger, so it does not make sense to limit the incoming messages by type.
Therefore we take the a simple base class to derive our logger from,
and that is `AcceptActor`.

The example will consist of one actor and the console, which sends a log
message to the logger actor.
<p align="center"><img src="https://github.com/devlaam/Leucine/wiki/images/AcceptActor.svg"></p>

This actor takes two parameters. The first is the companion which defines the base
type of all letters this actor can receive. The second is the name the actor gets,
or a placeholder thereof. Later more on the that. The only obligation the user
has is to implement one receive method that handles all possible letters. In this
example `receive` returns a `Unit`, and this must be indicated as such. Otherwise
a type error is the result. The reason behind this will  become clear in a minute.

For example:
```Scala
class Logger extends AcceptActor(Logger,"logger") :

  /* Report that this logger has started. */
  println("Started Logger")

  /* Level of the messages that are printed. Can be changed by during runtime. */
  private var level: Level = Logger.Level.Debug

  /* Receive method that handles the incoming logger and control messages, ignore the sender here. */
  def receive(letter: Letter, sender: Sender): Unit = letter match
    case Logger.Message(level,text)  => if level.ordinal <= this.level.ordinal then println(text)
    case Logger.Switch(level: Level) => this.level = level

```
BTW, the purpose here is not to develop the most sophisticated logger,
(there is a better one in the [demos](https://github.com/devlaam/Leucine/blob/master/shared/src/main/scala/s2a/leucine/demo/log/logger.scala))
but to illustrate the workings of Leucine. Feel free to extend the example to
your liking.

The letters are to be defined in the companion object.
So that the definition could look like this:
```Scala
object Logger extends AcceptDefine, Stateless :

  /* Relevant logger levels */
  enum Level { case Error, Warning, Info, Debug }

  /* Logger.Letter is the base type for all letters: */
  sealed trait Letter extends Actor.Letter[Actor]

  /* Letter that contains the level and content of the log message. */
  case class Message(level: Logger.Level, text: String) extends Letter

  /* Letter to dynamically switch the level of the messages. */
  case class Switch(level: Logger.Level) extends Letter
```
There are a few remarks that must be made:

* the name of the `sealed trait` that acts as base trait for all letters is not free
to choose. It must be `Letter`, and must be derived from `Actor.Letter[Actor]` for
the `AcceptActor`.
* The companion object is derived from `AcceptDefine`. This is needed since it is a parameter
in the definition of the class `Logger` (in `AcceptActor`).
* For now, we also derive from `Stateless`. Actors are stateful by default, and the `receive`
method in that case should return a function `State => State`.  If we do not want
this, this must be explicitly indicated by deriving the companion object from `Stateless` and
let the `receive(...)` method return `Unit`.

Now with this machinery in place we can start making use of it.
A logger usually is a general accessible object, so we could just
define a globally available val:
```Scala
object Main :

  /* Define the logger */
  val logger = new Logger

  /* And make use of it like this: */
  def main(args: Array[String]): Unit =
    logger ! Logger.Message(Logger.Level.Info,"First log message")
```
with some imports, the log entries can be shorted to `logger ! Message(Info,"First log message")`.
If you don't like the `!` operator, the `send` method is available as well. From the code:
```Scala
/**
   * Send a letter to the actor, no need to specify the sender. Returns true if the letter was accepted
   * for delivery. Note, this does not mean it also processed. In the mean time the actor may stop. */
  def send(letter: Letter, sender: Sender = Actor.Anonymous): Boolean
```
This gives a bit of extra information, for it returns if the letter was excepted for delivery.
In normal cases you can simply assume this, but it is possible to set limits to the number
of letters that can be stored in the mailbox. Also, if the actor has seized operations before you
send the letter, this returns false.

Also observe that the `sender` parameter is optional. We may define it, but do not have to. This
is because the `AcceptActor` is meant for a service that expects messages from many, if not all,
actors in the system. The type of the letter is leading here, not so who is sending it. And if
we do not handle the `sender` in the `receive` method, why would we specify it then? Well ... one
reason could be for debugging, but that will be discussed in the part that treats the `ActorMonitor`.

As you can see, we derived all Letters from the sealed trait `Logger.Letter`.
This has the advantage that, should you
forget to process a letter type in the receive method, you will be warned, after removing the line
```Scala
    case Logger.Switch(level: Level) => this.level = level
```
we get
```
[warn] -- [E029] Pattern Match Exhaustivity Warning: ...scala3/src/main/scala/LeucineTest.scala:16:39
[warn] 16 |  def receive(letter: Letter, sender: Sender) = letter match
[warn]    |                                                ^^^^^^
[warn]    |              match may not be exhaustive.
[warn]    |              It would fail on pattern case: Logger.Switch(_)
[warn]    |    case Logger.Message(level,text)  => if level.ordinal <= this.level.ordinal then println(text)

```
So you can take action and add one more match case.

If you now run this example from within sbt, you should get something like:
```
sbt:scala3> run
[info] compiling 1 Scala source to ...scala3/target/scala-3.2.1/classes ...
[info] running Main
Started Logger
First log message
```
You can also [try this in Scastie](https://scastie.scala-lang.org/devlaam/Zs0RrflSSzyiibxMiXllkg).

Note that this application terminates by itself. There is no lifetime management
active on the actor, so it is garbage collected after all instructions are completed.
This is nice for small systems, but not so for larger ones. A solution to this
will be discussed later on.


### Example: The Logger with memory.

As stated before, per default all actors are stateful. Of course you can always store
state in a `var` and that is perfectly legal (as long as no mutable state leaks out
of the actor). We have done this in the example above. But there is also a purely
functional way.

To show this we extend the example just a little and get rid of the `var`. Let's start
the discussion with the companion object now. This is defined as follows:
```Scala
object Logger extends AcceptDefine :

  /* Relevant logger levels*/
  enum Level { case Error, Warning, Info, Debug }

  /* Logger.Letter is the base type for all letters: */
  sealed trait Letter extends Actor.Letter[Actor]

  /* Letter that contains the level and content of the log message. */
  case class Message(level: Level, text: String) extends Letter

  /* Letter to dynamically switch the level of the messages. */
  case class Switch(level: Level) extends Letter

  /* Print the logs up to now */
  case object Print extends Letter

  /* The State holds two parameters, the number of errors until now
   * and the current logging level. */
  case class State(level: Level, errors: Int) extends Actor.State :
    def register(level: Level) = level match
      case Level.Error => copy(errors = errors + 1)
      case _           => this
    def relevel(level: Level): State = copy(level = level)
    def logit(level: Level): Boolean = level.ordinal <= this.level.ordinal

  /* Start logging at the info level, without any errors. */
  def initial: State = State(Level.Info,0)
```
The mixin `Stateless` is gone and instead we have now defined a `case class State`
which derives from `Actor.State`. Again, both are required. It does not have to be
a `case class`, a trait or class will also do just fine, as long as it defines
the type `State`. Its base type must be `Actor.State`. It holds two fields which can
change as letters are handled. It is also obligatory to define a state to start with,
called `initial`.
Furthermore, the `State` has some convenience methods that make the transition from
one state to the next easier. And since we keep the current log level in the state,
we may just as well define a method `logit` that decides if we should print a log or not.

Besides that, we have defined one new letter, which allows us to see the
content of the state: `Logger.Print` as `case object`.

Now, have a look a the modified actor class:
```Scala
class Logger extends AcceptActor(Logger,"logger") :

  /* Report that this logger has started. */
  println("Started Logger")

  /* Receive method that handles the incoming logger and control messages. */
  def receive(letter: Letter, sender: Sender): State => State = (state: State) => letter match
    case Logger.Message(level,text)  =>
      if state.logit(level) then println(text)
      state.register(level)
    case Logger.Switch(level: Logger.Level) =>
      state.relevel(level)
    case Logger.Print =>
      println(state.toString())
      state
```
Most noticeable changes are the disappearance of the `var level` and the change
in return type of the `receive` method. It now expects a function `State => State`.
Unfortunately we must also spell the type out, otherwise a compiler error is the
result, just like in the former case with `Unit`. Alternatively you can use
`Receive` as return type (in both situations) and let the compiler do the work.
That would be
```Scala
def receive(letter: Letter, sender: Sender): Receive = (state: State) => letter match
```
Here it also implies of course that all match cases must return a value of the
type `State`. Implementation of the different
situations is, with the convenience methods, straightforward.

Finally, lets put this to the test:
```Scala
object Main :

  /* Define the logger */
  val logger = new Logger

  /* And make use of it like this: */
  def main(args: Array[String]): Unit =
    logger ! Logger.Message(Logger.Level.Info,"First log message")
    logger ! Logger.Message(Logger.Level.Error,"Things go wrong")
    logger ! Logger.Message(Logger.Level.Debug,"This is ignored")
    logger ! Logger.Switch(Logger.Level.Debug)
    logger ! Logger.Message(Logger.Level.Debug,"But not this time")
    logger ! Logger.Print
```
Which results in:
```
Started Logger
First log message
Things go wrong
But not this time
State(Debug,1)
```
This is probably what we would expect. First, the message that the Logger has been constructed,
then the first log message. The error message is printed but the next debug message is not
for the level is still to low. After changing it, the next message comes though. Finally we ask
for the end state, which reflects the new log level, and shows that one error log was received.

You can also [try this in Scastie](https://scastie.scala-lang.org/devlaam/BostAU4DT3mS4zZp3KczSQ).



