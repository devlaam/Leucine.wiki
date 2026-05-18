## `LogAid`: Logging without locking

**Text compliant with Leucine version 0.7.x (in preparation)**


### Introduction
Logging is usually provided by some external logging framework. However, if you make use
of an actor framework the logging framework must cooperate with that actor framework,
otherwise it may severely reduce the performance of the application.
On the other hand Leucine is not a logging framework and does not want to include
some particular logging framework as basis. This is for you to decide. Therefore Leucine
provides a log transporter mechanism. The logs you made are collected per actor and
transported to a single access point in a thread aware fashion, so
that no extra locking is required. At the access point you can just do `println` or route the
information to the logging framework of your preference.

Furthermore, all log calls are performed on a global Logger object you create yourself.
This object typically holds all the settings and configurations related to logging. So there is no need to
search the directory tree for obscure places where these values might be stored. If you want
to make them runtime configurable, you may load and read that configure file in the object constructor.
Or, if you want to make use of decent defaults for production, beta testing or development,
you can mixin the predefined setting traits.


### Basic setup

#### Using predefined settings
The minimal logger definition would look like this:
```Scala
object Logger extends ActorLogger, DefaultLoggerProcessing, ProductionLoggerSettings
```
Now, it is ready to use. This logger is intended to be used for code in production work (log level set at `Info`)
and processes the log entries with `println`. Let's see it in action. To that end we make use of
the example in [WideActor](https://github.com/devlaam/Leucine/wiki/WideActor) in simplified form and replace the `println`
with log statements. To start and stop the logger we register it at the actorGuard, and to make use of logger optimization we
must mixin a `LogAid` at each actors (note, this is only needed at actor definition, not at other classes.) The code becomes:

```Scala
class PingActor extends WideActor(PingActor,"Ping"), LogAid(Logger) :
  def receive(letter: Letter, sender: Sender): Receive = (letter,sender) match
    case (Letters.Start, source: PongActor) =>
      Logger.info("Ping received Start")
      source ! Letters.Ping
    case (Letters.Pong, source: PongActor) =>
      Logger.info("Ping received Pong")
      source ! Letters.Stop
    case (Letters.Stop, _) =>
      Logger.warn("Ping received Stop")
      stop(Actor.Stop.Direct)

class PongActor extends WideActor(PongActor,"Pong"), LogAid(Logger) :
  def receive(letter: Letter, sender: Sender): Receive = (letter,sender) match
    case (Letters.Ping, source: PingActor) =>
      Logger.info("Pong received Ping")
      source ! Letters.Pong
    case (Letters.Stop,source: PingActor) =>
      source ! Letters.Stop
      Logger.warn("Pong received Stop")
      stop(Actor.Stop.Direct)

object PongActor extends WideDefine, Stateless
object PingActor extends WideDefine, Stateless

object Letters :
  case object Ping  extends Actor.Letter[Actor]
  case object Pong  extends Actor.Letter[Actor]
  case object Start extends Actor.Letter[Actor]
  case object Stop  extends Actor.Letter[Actor]

object Logger extends ActorLogger, DefaultLoggerProcessing, ProductionLoggerSettings

object Main :
  ActorGuard.register(Logger)

  val pingActor = new PingActor
  val pongActor = new PongActor

  def main(args: Array[String]): Unit =
    pingActor.send(Letters.Start,pongActor):Unit
    ActorGuard.watch(false,1.seconds)
```
Execution should result in:
```
LOG( 1;   Info; #1; 2026-05-18 16:54:20; Channel(AppPrd); Thread(pool-1-thread-5) Actor(Ping); Method(PingActor.receive); Ping received Start)
LOG( 2;   Info; #2; 2026-05-18 16:54:20; Channel(SysPrd); Thread(main) Actor(); Method(ActorLogger.start); Logger started.)
LOG( 3;   Info; #3; 2026-05-18 16:54:20; Channel(AppPrd); Thread(pool-1-thread-6) Actor(Pong); Method(PongActor.receive); Pong received Ping)
LOG( 4;   Info; #4; 2026-05-18 16:54:20; Channel(AppPrd); Thread(pool-1-thread-7) Actor(Ping); Method(PingActor.receive); Ping received Pong)
LOG( 5;   Warn; #1; 2026-05-18 16:54:20; Channel(AppPrd); Thread(pool-1-thread-9) Actor(Ping); Method(PingActor.receive); Ping received Stop)
LOG( 6;   Warn; #2; 2026-05-18 16:54:20; Channel(AppPrd); Thread(pool-1-thread-8) Actor(Pong); Method(PongActor.receive); Pong received Stop)
LOG( 7;   Info; #5; 2026-05-18 16:54:20; Channel(SysPrd); Thread(main) Actor(); Method(ActorLogger.stop); Logger stopped.)
```
You can see the code in [action](<LINK>) in Scastie. Observe the following:
- Each entry log is numbered
- Each kind of log is counted separately
- Timing has a resolution of seconds
- Each log is published in a channel, here called `AppPrd`, short for Application In Production.
- Shows the thread the actor is currently running on,
- Shows the actor the log is running in
- Shows from which method the log called.

However, the first thing we most likely want to change is the log level and timing resolution. This can simply be done on
the Logger object itself. Change the code to

```Scala
object Logger extends ActorLogger, DefaultLoggerProcessing, ProductionLoggerSettings :
  import ActorLogger.{Level,Timing}
  final override def passLevel = Level.Warn
  final override def timing    = Timing.Millis
```
When this is run, we get:
```
LOG( 1;   Warn; #1; 2026-05-18 17:56:31.791; Channel(AppPrd); Thread(pool-1-thread-8) Actor(Pong); Method(PongActor.receive); Pong received Stop)
LOG( 2;   Warn; #2; 2026-05-18 17:56:31.791; Channel(AppPrd); Thread(pool-1-thread-9) Actor(Ping); Method(PingActor.receive); Ping received Stop)
```
So only the log entries with level 'Warn' are shown, and the timing resolution has increased to milliseconds. However, since we are
using `ProductionLoggerSettings` we can only increase the log level, since these settings contain a `fixPassLevel` parameter set to
`Level.Info`. This means that all lower level log statements (such as `Debug`) were removed from the code at compile time. Should we want to see those we can make use of one of the other predefined settings (`BetaTestLoggerSettings` or `DevelopmentLoggerSettings`) or completely define our own. The latter will be discussed in the section "Advanced setup" below.


#### Explanation of the log levels

We already saw the levels `Info` and `Warn`. In Leucine we have the following levels (in order of importance):
- `Disable`: virtual level, level to (temporarily) disable all logging,
- `Fatal`: indicates that further processing is unreliable and shutdown is imminent.
- `Error`: severe disturbances in process handling, but system can continue with other tasks.
- `Warn`: indication that something is out of the ordinary, but processing can continue.
- `Info`: to keep the user informed about the systems whereabouts.
- `Beta`: to keep the developer informed about the systems whereabouts.
- `Debug`: to communicate internals of the system for diagnostic purposes.
- `Trace`: to follow the flow of the code for diagnostic purposes.

Compared to standard logging systems, the levels `Disable`, `Beta` and `Trace` maybe new to you. The first can be used to
stop (or eliminate) all logging in the system. This can be handy if the logging statements and communication share the same
channel.

Level `Beta` should be seen as `Debug` you want to keep. How often do we have a system with debug information running
in production because it delivers the information needed for further improvement? However, this is in fact misuse of the debug
logging. Therefore we created this level in between `Info` and `Debug`. The idea is that you promote relevant debug logging
to beta, so that you can run the Logger with `BetaTestLoggerSettings`. Regular debug logging is excluded, but the beta level
logs still provide the information needed for system analysis. Then, when the system is production ready, the only thing
that must be done is switch from `BetaTestLoggerSettings` to `ProductionLoggerSettings` to set the compile time level to `Info`.
All logging statements that were `Beta` and below, are removed from the code.


#### Transfer logging an other framework


### Advanced usage


#### Manual definition of the settings

#### Manual handling of the processing

#### The concept of channels

#### Runtime filtering of logging


#### Actor specific logging


#### Shielding confidential information

#### Incident counting







