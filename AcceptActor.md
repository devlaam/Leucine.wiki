## `AcceptActor`: Receiving your letters from anyone.

**Text compliant with Leucine version 0.7.x**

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


### Example: A simple Color Printer.

The color printer serves as an example for a service you could use in you system, to
process data from any source. Here we can define the color (red, green,blue) and the
device is should be formatted for (ANSI, XML, HTML).
Obviously, any other part of your application should be able to send messages
to the printer, so it does not make sense to limit the incoming messages by type.
Therefore we take the a simple base class to derive our printer from,
and that is `AcceptActor`.

The example will consist of one actor and the console, which sends a text
message to the printer actor.
<p align="center"><img src="https://github.com/devlaam/Leucine/wiki/images/AcceptActor.svg"></p>

This actor takes two parameters. The first is the companion which defines the base
type of all letters this actor can receive. The second is the name the actor gets,
or a placeholder thereof. Later more on the that. The only obligation the user
has is to implement one receive method that handles all possible letters. In this
example `receive` returns a `Unit`, and this must be indicated as such. Otherwise
a type error is the result. The reason behind this will  become clear in a minute.

For example:
```Scala
class Printer extends AcceptActor(Printer,"printer") :
  import Printer.*

  /* Report that this logger has started. */
  println("Started Printer Actor")

  /* Device to which the messages are printed. Can be changed by during runtime. */
  private var device: Device = Device.ANSI

  /* Receive method that handles the incoming printer and control messages. */
  def receive(letter: Letter, sender: Sender): Unit = letter match
    case Message(colour,text)  => println(format(colour,device,text))
    case Switch(device)        => this.device = device
```

The letters are to be defined in the companion object.
So that the definition could look like this:
```Scala
object Printer extends AcceptDefine :

  /* These are the devices the printer is able to handle. */
  enum Device :
    case ANSI, XML, HTML

  /* These are the colors the printer is able to handle. */
  enum Colour(val ansi: Int, val style: String) :
    case Red   extends Colour(31,"red")
    case Green extends Colour(32,"green")
    case Blue  extends Colour(34,"blue")

  /* Format the text according to the parameters for output. */
  def format(colour: Colour, device: Device, text: String) = device match
      case Device.ANSI  => s"\u001B[${colour.ansi}m${text}\u001B[0m"
      case Device.XML   => s"<${colour.style}>${text}</${colour.style}>"
      case Device.HTML  => s"<span style=\"color:${colour.style};\">${text}</span>"

  /* Make this class sealed so that the compile can check at the receiver method if
   * we were complete in the implementation of all message types */
  sealed trait Letter extends Actor.Letter[Actor]

  /* Class to send a colored message to the printer. */
  case class Message(colour: Colour, text: String) extends Letter

  /* Message to dynamically switch the device of the messages. */
  case class Switch(device: Device) extends Letter
```
There are a few remarks that must be made:

* the name of the `sealed trait` that acts as base trait for all letters is not free
to choose. It must be `Letter`, and must be derived from `Actor.Letter[Actor]` for
the `AcceptActor`.
* The companion object is derived from `AcceptDefine`. This is needed since it is a parameter
in the definition of the class `Printer` (in `AcceptActor`).
* Since version 0.7 Actors are stateless by default, so no more need to derive from `Stateless`.

Now with this machinery in place we can start making use of it.
A printer usually is a general accessible object, so we could just
define a globally available val:
```Scala
object Main :

  /* Define the printer */
  val printer = new Printer

  /* And make use of it like this: */
  def main(args: Array[String]): Unit =
    printer ! Printer.Message(Printer.Colour.Red,"This should be in red.")
    printer ! Printer.Switch(Printer.Device.XML)
    printer ! Printer.Message(Printer.Colour.Green,"Now it should be xml green.")
```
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

As you can see, we derived all Letters from the sealed trait `Printer.Letter`.
This has the advantage that, should you forget to process a letter type in the receive
method, you will be warned, after removing the line
```Scala
  case Switch(device) => this.device = device
```
we get
```
[warn] -- [E029] Pattern Match Exhaustivity Warning: ...scala3/src/main/scala/LeucineTest.scala:16:39
[warn] 16 |  def receive(letter: Letter, sender: Sender) = letter match
[warn]    |                                                ^^^^^^
[warn]    |              match may not be exhaustive.
[warn]    |              It would fail on pattern case: Logger.Switch(_)
```
So you can take action and add one more match case.

If you now run this example from within sbt, you should get something like:
```
sbt:test> run
[info] running AcceptActor.Main
Started Printer Actor
This should be in red.
<green>Now it should be xml green.</green>
```
since the default formatter in this case was XML.
You can also [try this in Scastie](https://scastie.scala-lang.org/devlaam/2Gl6kXHeQ86N93Bip5mIyA/5).

Note that this application terminates by itself. There is no lifetime management
active on the actor, so it is garbage collected after all instructions are completed.
This is nice for small systems, but not so for larger ones. A solution to this
will be discussed later on.



