## `TimingAid`: Send letters later, or handle I/O


### Introduction
Any system of services requires that
events happen on a certain moment, or that events from
the outside, that occur at unpredictable moments are
being acted upon. This facilities are provided by the
`TimingAid`, which can be mixed in into you actor class definition.
In two examples we will show how this can be done.

The general design is that, an event, whether caused
by an external I/O event or an expiring timer, will
send a letter to the actor itself. This letter is user
defined, and in the actor must explicitly be allowed
to receive letters from itself (except the
`AcceptActor` which accepts letters from any actor,
so also from itself).

Furthermore, each event is coupled to an anchor, which
can explicitly be defined. If you only have one event
in the actor where `TimingAid` is mixed in, this is not
needed, but if you define more events and use the default
anchor only, the second event will erase the first. An
anchor is simply an object.

### Letters send with delay
Let us look at a practical example. Remember the application
[Time Server](https://github.com/devlaam/Leucine/wiki/SelectActor#time-server-for-multiple-connections)
that acted as an example for the `Select Actor`?
That application server the time only when a new connection
came in. Let us transform it such, that is automatically
provides the time on each connection in some interval.

#### Provider
Now we start with the provider that must send messages
automatically. The companion object need to be adapted
so it can accept messages from itself, and since it
can now start by itself, no messages need to be taken
from anyone else.
```Scala
object Provider extends SelectDefine, Stateless:
  /* Only accept messages from myself, required for timing */
  type Accept = Provider
  /* Base type of all Provider Letters */
  sealed trait Letter extends Actor.Letter[Accept]
  /* Letter that tells we must send a new time message. */
  case object Send extends Letter
```
The class definition now contains the mixin `TimingAid`
and an extra parameter `interval` to define the time between
the time transmissions.
```Scala
class Provider(name: String, interval: FiniteDuration) extends SelectActor(Provider,name), TimingAid :

  /* Send a message after four seconds. */
  post(Provider.Send,interval)

  /* Send to the client that we are connected. */
  println(s"Provider constructed for connection $name")

  /* Handle the messages, which is only the posted letter in this case. */
  def receive(letter: Letter, sender: Sender): Unit = letter match
    case Provider.Send =>
      /* Report the new message */
      val datetime = new Date().toString
      println(s"Provider $name says: $datetime")
      /* Send a new message after a new interval seconds. */
      post(Provider.Send,interval)

  /* If this actor is stopped, we must close the connection. */
  override def stopped(cause: Actor.Stop, complete: Boolean) =
    println(s"Provider stopped, goodbye $name.")
```
Notice how we define the timer with the call to `post`. The
first parameter of the method contains the letter that should
be send. The second is the delay for this letter. The, optional,
third anchor parameter is not needed, since we utilize one
timer in this actor only. If you have a need for more timers,
each should be given a separate anchor, otherwise the second
timer will overwrite the first. The anchors are required as
reference should you want to cancel a timer before hand with
`dump(anchor)`. The anchor can be any object, the default anchor
is `this`.


#### Server
Here we have some minor changes as well. The companion object
now looks like:
```Scala
object Server extends SelectDefine, Stateless :
  /* Only accept messages from myself (required for the timing) and outside. */
  type Accept = Server | Anonymous
  /* Base type of all Server Letters */
  sealed trait Letter extends Actor.Letter[Accept]
  /* Letter that requires a connection */
  case class Connect(name: String, interval: FiniteDuration) extends Letter
  /* Letter that indicates the connection is over. */
  case object Terminate extends Letter
```
Notice we must accept here messages from ourselves as well. Furthermore we
extended the definition of `Connect` to hold the interval time for
each new connection.

The class definition becomes:
```Scala
class Server(runtime: FiniteDuration) extends SelectActor(Server,"server"), TimingAid :

  /* Keep all providers here */
  var providers : List[Provider] = Nil

  /* Make sure this demo ends after runtime */
  post(Server.Terminate,runtime)

  /* Send to the client that we have started. */
  println(s"Server Constructed, will run for $runtime.")

  /* Handle all incoming letters. */
  protected def receive(letter: Letter, sender: Sender): Unit = letter match
    /* The new connection will come in as a letter with a connection name. */
    case Server.Connect(name,interval) =>
      println(s"Accepted a connection with name: $name.")
      /* We see the providers as workers and generate automatic names for them. */
      providers = new Provider(name,interval) :: providers
    /* The request has come to close stop this server. */
    case Server.Terminate =>
      println("Server Termination Request")
      /* Stop all providers directly. */
      providers.foreach(_.stop(Actor.Stop.Direct))
      /* Stop the server actor directly. */
      stop(Actor.Stop.Direct)

  override def stopped(cause: Actor.Stop, complete: Boolean) =
    /* Decently say goodbye */
    println("Server stopped.")
```
where we have added a parameter for the total time the server is allowed
to run. This is used in the statement `post(Server.Terminate,runtime)`.
Furthermore the `Server.Connect` handler has been extended to pass the
interval time on to the `Provider`.

#### Main method.
The main becomes a little more involved, since we now want to be
able to send a new connection name together with its connection
interval. We get:
```Scala
object Main :

  /* All messages send from here are from an Anonymous source. */
  given Actor.Anonymous = Actor.Anonymous

  /* Define the Server, demo runs for 60 seconds */
  val server = new Server(60.seconds)

  println("Demo started, type 'exit' to terminate.")

 /* Analyze the user input (from Console) to see what must be done. Return if we need to continue */
  def process(cmd: String): Boolean =
    /* Read the first part as string and the second, if available as integer. */
    cmd.split(" ") match
      case Array(cmd)       => Some(cmd)
      case Array(name,time) => time.toIntOption.map((name,_))
      case _                => None
    /* Now see what the contents of the input where */
    match
      /* The user requests a new connection */
      case Some((name:String,sec: Int)) if sec>0 => server ! Server.Connect(name,FiniteDuration(sec,SECONDS)); true
      /* The user needs help */
      case Some("help")                          => println("Type '<connection name> <time in seconds>' or 'exit'."); true
      /* The user wants to stop */
      case Some("exit")                          => server ! Server.Terminate; false
      /* In all other cases we do not understand the users wishes, so provide a way to obtain help. */
      case _                                     => println("Unknown or invalid command, type 'help'."); true

  /* Loop for each command, give the app some room to handle the request. */
  def main(args: Array[String]): Unit = while process(StdIn.readLine) do Thread.sleep(100)
```
In this example we set the total run time of the server to be one minute. After that
timer expires now new connections will be accepted. You still need to type `exit`
explicitly though, to stop the demo.  Do not forget to add the preamble:
```Scala
import java.util.Date
import scala.concurrent.duration.{DurationInt,FiniteDuration,SECONDS}
import scala.io.StdIn
import s2a.leucine.actors.*

given ActorContext = ActorContext.system
```

We may get the following run (from with sbt):
```
sbt:scala3> run
[info] compiling 1 Scala source to .../target/scala-3.2.1/classes ...
[info] running Main
Server Constructed, will run for 60 seconds.
Demo started, type 'exit' to terminate.
peter 10
Accepted a connection with name: peter.
Provider constructed for connection peter
mary 8
Accepted a connection with name: mary.
Provider constructed for connection mary
joan 4
Accepted a connection with name: joan.
Provider constructed for connection joan
Provider peter says: Sat May 27 11:26:50 CEST 2023
Provider mary says: Sat May 27 11:26:53 CEST 2023
Provider joan says: Sat May 27 11:26:53 CEST 2023
Provider joan says: Sat May 27 11:26:57 CEST 2023
Provider peter says: Sat May 27 11:27:00 CEST 2023
Provider mary says: Sat May 27 11:27:01 CEST 2023
Provider joan says: Sat May 27 11:27:01 CEST 2023
Provider joan says: Sat May 27 11:27:05 CEST 2023
Provider mary says: Sat May 27 11:27:09 CEST 2023
Provider joan says: Sat May 27 11:27:09 CEST 2023
Provider peter says: Sat May 27 11:27:10 CEST 2023
Provider joan says: Sat May 27 11:27:13 CEST 2023
Provider mary says: Sat May 27 11:27:17 CEST 2023
Provider joan says: Sat May 27 11:27:17 CEST 2023
Provider peter says: Sat May 27 11:27:20 CEST 2023
Provider joan says: Sat May 27 11:27:21 CEST 2023
Provider mary says: Sat May 27 11:27:25 CEST 2023
Provider joan says: Sat May 27 11:27:25 CEST 2023
Provider joan says: Sat May 27 11:27:29 CEST 2023
Provider peter says: Sat May 27 11:27:30 CEST 2023
Provider mary says: Sat May 27 11:27:33 CEST 2023
Provider joan says: Sat May 27 11:27:33 CEST 2023
Server Termination Request
Provider stopped, goodbye joan.
Provider stopped, goodbye mary.
Provider stopped, goodbye peter.
Server stopped.
exit
[success] Total time: 68 s (01:08), completed 27 May 2023, 11:27:42
sbt:scala3>
```
For the [demonstration in Scastie](https://scastie.scala-lang.org/4Rbos6qUQMqMTAiO3X1uRQ)
we predefined this input and reduced the runtime by an order to save resources.


### Letters send due to an event








$\textcolor{red}{\mbox{\scriptsize{}TO BE COMPLETED}}$
