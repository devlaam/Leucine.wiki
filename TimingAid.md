## `TimingAid`: Send letters later, or handle I/O

**Text compliant with Leucine version 0.7.x**

### Introduction
Any system of services requires that
events happen on a certain moment, or that events from
the outside, that occur at unpredictable moments, are
being acted upon. This facilities are provided by the
`TimingAid`, which can be mixed in into your actor class definition.
In two examples we will show how this can be done.

The general design is that an event, whether caused
by an external I/O event or an expiring timer, will
send a letter to the actor itself. This letter is user
defined, and the actor must explicitly be allowed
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
That application served the time only when a new connection
came in. Let us transform it such, that it automatically
provides the time on each connection in some interval. The
methods at our disposal are:
```Scala
/**
 * A letter is send to myself after the delay. If there is already a letter posted under this
 * anchor, it will replace that letter. The original is guaranteed not to arrive, even if the
 * timer has already expired during execution of this letter. If the actor was asked to finish,
 * the letter will NOT be posted AND the original letter is removed as well, if present.
 * Returns if the post was accepted. */
protected def post[Sender >: This <: Accept](letter: MyLetter[Sender], delay: FiniteDuration, anchor: Object = this): Boolean

/**
 * Stop a scheduled letter, after clearTiming() it is guaranteed that no letters will arrive on this
 * anchor, even if the timer has already expired during execution of this letter. */
protected def clearTiming(anchor: Object = this): Unit

/** Stop all timers and make sure no delayed letters arrive any more */
protected def clearAllTiming(): Unit = eventsCancel()
```
where it is assumed these methods are called during the execution of
a letter. You may ignore the type signatures for now, usually they
are inferred by the compiler correctly.

Below we look at some examples.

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
  post(Provider.Send,interval):Unit

  /* Send to the client that we are connected. */
  println(s"Provider constructed for connection $name")

  /* Handle the messages, which is only the posted letter in this case. */
  def receive(letter: Letter, sender: Sender): Unit = letter match
    case Provider.Send =>
      /* Report the new message */
      val datetime = new Date().toString
      println(s"Provider $name says: $datetime")
      /* Send a new message after a new interval seconds. */
      post(Provider.Send,interval):Unit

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
`clearTiming(anchor)`. The anchor can be any object, the default anchor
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
Notice we must accept messages from ourselves as well. Furthermore we
extended the definition of `Connect` to hold the interval time for
each new connection.

The class definition becomes:
```Scala
class Server(runtime: FiniteDuration) extends SelectActor(Server,"server"), TimingAid :

  /* Keep all providers here */
  var providers : List[Provider] = Nil

  /* Make sure this demo ends after runtime */
  post(Server.Terminate,runtime):Unit

  /* Send to the client that we have started. */
  println(s"Server Constructed, will run for $runtime.")

  /* Handle all incoming letters. */
  protected def receive(letter: Letter, sender: Sender): Unit = letter match
    /* The new connection will come in as a letter with a connection name. */
    case Server.Connect(name,interval) =>
      println(s"Accepted a connection with name: $name.")
      /* We see the providers as workers and generate automatic names for them. */
      providers = new Provider(name,interval) :: providers
      /* Since the new provider sends only messages to itself, it must be started */
      providers.head.start()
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
For the [demonstration in Scastie](https://scastie.scala-lang.org/devlaam/080kif2EQCG6CbjfhPwSjg)
we predefined comparable input and reduced the runtime to save resources.


### Letters send due to an event
The other feature of `TimingAid` is that it can wait for an
external event to happen. This is always second best. If possible,
organize the code in such a way that this event
sends a letter to the actor directly. However, sometimes this is
not possible. In that situation the method `expect` comes to the
rescue.

The new method at our disposal is:
```Scala
/**
 * Send a letter to yourself the moment an event takes place. When this happens the function
 * fulfill should produce this letter to be put on the events queue.  The fulfill should
 * not block, if it does, it will hold the current thread. This may also hold the whole
 * application in a single threaded environment, but will at minimum reduce the number of
 * usable threads in the underlying pool by one, As long as the event did not yet arrive,
 * fulfill should produce None asap. It will be probed somewhat later once more. If the actor
 * was asked to finish, the request will be ignored AND any former timer/expectation on
 * this anchor is cleared as well, if present. Returns if the expectation was accepted. */
protected def expect[Sender >: This <: Accept](fulfill: => Option[MyLetter[Sender]], anchor: Object = this): Boolean
```
The underlying idea is that the process that will flip from `None` to `Some[Letter[_]]` eventually is
periodically probed, preferably in idle time until it flips. At that moment, the letter is send to
the actor for further action.

We will not discuss a full new example here, but refer to the
[Time Server demo](https://github.com/devlaam/Leucine/tree/master/shared/src/main/scala/s2a/leucine/demo/clock).
In there we have an application similar to the one
discussed above, but this one serves the time messages over a TCP
socket. Prior to version 0.5 of the Native implementation there was only one thread.
For the server socket there was no other option then to use a blocking Java socket.
Since this would exhaust our thread pool quickly if left unchanged, we choose to implement
a timeout of 1ms and probe it using `expect`. Since Leucine is now also multi threading on
Native, this is not needed anymore.

The server class (called `Listener` here), now reads:
```Scala
/* This class captures the incoming connection an creates a new actor for each. It is derived from
 * SelectActor since we have few letters, with dual use. As a best practice we define the letters Listener
 * is able to process in the companion object, and use Listener.Letter as the base type. Furthermore we
 * need to mix TimingAid in for we need letters that arrive after a certain period (with 'post') is over
 * as well as the ability to wait for an i/o event (with 'expect').
 * Since this Actor spawns other other we want to automatically terminate when it stops, we make it
 * root of the family. Direct children of this actor may receive letters of the type Provider.Letter. */
class Listener extends SelectActor(Listener,"server"), TimingAid, LogAid(Logger), FamilyRoot() :
  import Auxiliary.toUnit
  Logger.trace(Logger.Clock)

  /* Time this demo will last. */
  private val runtime = 60.seconds

  println(s"Listener Constructed, will run for $runtime.")

  /* We use different timer methods, which need different anchors so they do not overwrite each other. */
  private val terminationAnchor = new Object
  private val expectationAnchor = new Object

  /* Make sure this server ends after 60 seconds. It is just for testing. */
  post(Listener.Terminated,runtime,terminationAnchor).toUnit

  /* First create the generalized serverSocket. This should not fail. */
  private val serverSocket: ServerSocket = new ServerSocketImplementation

  /* Now see if we can use a callback implementation. If so, this is favored for
   * it uses less resources compared to i/o polling by 'expect'. Anytime a new connection
   * arrives we send a letter to ourselves with the connection enclosed. */
  private val useCallback = serverSocket.onConnect(socket =>
    Logger.trace(Logger.Clock)
    Logger.debug("Callback called.")
    send(Listener.Connect(socket),Actor.Anonymous).toUnit )

  /* See if there anyone knocking on the door. We need this if there is no callback
   * function on the platform available. */
  private def connect: Option[Listener.Letter] =
    Logger.trace(Logger.Clock)
    /* Test if we have a request for a connection. */
    serverSocket.request()
    /* This may result in an error, if ... */
    if serverSocket.error.isEmpty
    /* ... not map the connection, if any on a letter */
    then serverSocket.connection.map(Listener.Connect(_))
    /* ... so then */
    else
      /* ... report the problem */
      Logger.warn(s"Exception on ServerSocket: ${serverSocket.error}")
      /* ... stop the server by sending the termination letter. */
      Some(Listener.Terminated)

  /* Try to open the socket on port 8180.  */
  serverSocket.open(8180)

  /* See if the port was successfully opened ... */
  if serverSocket.error.isEmpty
  then
    /* ... if so report this */
    println("ServerSocket Open on port 8180, try to make a connection.")
    /* ... and wait for the first connection, if needed */
    if !useCallback then expect(connect,expectationAnchor).toUnit
  else
    /* ... if not report this */
    Logger.warn(s"ServerSocket cannot be opened: ${serverSocket.error}")
    /* ... and stop the server. */
    stop(Actor.Stop.Direct)


  /* Handle all incoming letters. */
  final protected def receive(letter: Letter, sender: Sender): Unit =
    Logger.trace(Logger.Clock)
    letter match
      /* The new connection will come in as a letter. */
      case Listener.Connect(socket) =>
        Logger.info("Accepted a connection.")
        /* We see the providers as workers and generate automatic names for them. And, since the Providers only
         * send messages to themselves they must be manually started. */
        (new Provider(socket,this)).start()
        /* Be ready for a new connection. */
        if !useCallback then expect(connect,expectationAnchor).toUnit
      /* The request has come to close stop this server. */
      case Listener.Terminated =>
        Logger.info("Listener Termination Request")
        /* Cancel the expectation for a new connection.
         * BTW, this is automatic in stopDirect, for illustration only. */
        clearTiming(expectationAnchor)
        /* Stop the actor. */
        stop(Actor.Stop.Direct)

  final protected override def except(letter: Listener.Letter, sender: Sender, cause: Exception, size: Int): Unit =
    Logger.trace(Logger.Clock)
    Logger.warn(s"Exception Occurred: ${cause.getMessage()}")

  final protected override def stopped(cause: Actor.Stop, complete: Boolean) =
    Logger.trace(Logger.Clock)
    println("Listener stopped")
    /* Decently close this socket. */
    serverSocket.close()
```

