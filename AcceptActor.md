## `AcceptActor`: Receiving Letters from anyone.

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

### Example: The Logger.

A logger is a good first example of a service you might need in your system.
Obviously, any other part of your application should be able to send messages
to the logger, so it does not make sense to limit the incoming messages by type.
Therefore we take the a simple base class to derive our logger from,
and that is `AcceptActor`.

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

  /* Receive method that handles the incoming logger and control messages. */
  def receive(letter: Letter): Unit = letter match
    case Logger.Message(level,text)  => if level.ordinal <= this.level.ordinal then println(text)
    case Logger.Switch(level: Level) => this.level = level

```
BTW, the purpose here is not to develop the most sophisticated logger,
(there is a better one in the [demos](https://github.com/devlaam/Leucine/blob/develop/shared/src/main/scala/s2a/leucine/demo/logger.scala))
but to illustrate the workings of Leucine. Feel free to extend the example to
your liking.

The letters are for example defined in the companion object.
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
the AcceptActor.
* The companion object is derived from AcceptDefine. This is needed since it is a parameter
in the definition of the class `Logger` (in `AcceptActor`).
* For now, we also derive from `Stateless`. Actors are stateful by default, and the `receive`
method in that case should return a function `State => State`.  If we do not want
this, this must be explicitly indicating by deriving the companion object from Stateless and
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
/** Send a letter to the actor, no need to specify the sender. Returns if the letter was accepted
 * for delivery. Note, this does not mean it also processed. In the mean time the actor may stop. */
def send(letter: MyLetter): Boolean
```
This gives a bit of extra information, for it returns if the letter was excepted for delivery.
In normal cases you can simply assume this, but it is possible to set limits to the number
of letters that can be stored in the mailbox. Also, if the actor has seized operations, this
returns false.

As you can see, we derived all Letters from the sealed trait `Logger.Letter`.
This has the advantage that, should you
forget to process a letter type in the receive method, you will be warned:
```
[warn] -- [E029] Pattern Match Exhaustivity Warning: ...scala3/src/main/scala/LeucineTest.scala:16:39
[warn] 16 |  def receive(letter: Letter) = letter match
[warn]    |                                ^^^^^^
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
You can also [try this in Scastie](https://scastie.scala-lang.org/Smsfv6HyRS236ij8s3fIcg).

Note that this application terminates by itself. There is no lifetime management
active on the actor, so it is garbage collected after all instructions are completed.
This is nice for small systems, but not so for larger ones. A solution to this
will be discussed later on.




