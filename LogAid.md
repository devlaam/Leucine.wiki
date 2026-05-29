## `LogAid`: Logging without locking

**Text compliant with Leucine version 0.7.x (in preparation)**

$\textcolor{red}{\mbox{\scriptsize{}PAGE UNDER CONSTRUCTION}}$

### Introduction
Logging is usually provided by some external logging framework. However, if you make use
of an actor framework the logging framework must cooperate with that actor framework,
otherwise it may severely reduce the performance of your application. If you already have a
logging framework that is thread aware and does not context switch at each log, that may
already be good enough. But Leucine provides you with build logging capabilities that
work together with the actors.

On the other hand Leucine itself is not a logging framework and does not want to include
some particular logging framework as basis. That would introduce dependencies. This is
for you to decide. Therefore Leucine provides a log transporter mechanism. The logs you made
are collected per actor and transported to a single access point in a thread aware fashion, so
that no extra locking is required during the time the actors work. At the access point
you can just do `println`, use a file appender or route the information to the logging
framework of your preference.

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
with log statements. To start and stop the logger we register it at the `ActorGuard`, and to make use of logger optimization we
must mixin a `LogAid` at each actor (note, this is only needed at actor definition, not at other classes.) The code becomes:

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
Log(  1;  Info;   #1; 2026-05-23T21:18:34; Channel(AppPrd); Thread(pool-1-thread-5); Actor(Ping); Method(PingActor.receive); Ping received Start)
Log(  2;  Info;   #2; 2026-05-23T21:18:34; Channel(SysPrd); Thread(main); Method(ActorLogger.start); Logger started.)
Log(  3;  Info;   #3; 2026-05-23T21:18:34; Channel(AppPrd); Thread(pool-1-thread-6); Actor(Pong); Method(PongActor.receive); Pong received Ping)
Log(  4;  Info;   #4; 2026-05-23T21:18:34; Channel(AppPrd); Thread(pool-1-thread-7); Actor(Ping); Method(PingActor.receive); Ping received Pong)
Log(  5;  Warn;   #1; 2026-05-23T21:18:34; Channel(AppPrd); Thread(pool-1-thread-9); Actor(Ping); Method(PingActor.receive); Ping received Stop)
Log(  6;  Warn;   #2; 2026-05-23T21:18:34; Channel(AppPrd); Thread(pool-1-thread-8); Actor(Pong); Method(PongActor.receive); Pong received Stop)
Log(  7;  Info;   #5; 2026-05-23T21:18:34; Channel(SysPrd); Thread(main); Method(ActorLogger.stop); Logger stopped.)
```
You can see the code in [action](<LINK>) in Scastie. Observe the following:
- Each entry log is numbered
- Each kind of log is counted separately
- Timing has a resolution of seconds
- Your logs are published in the channel `AppPrd`, short for "Application In Production".
- Leucine publishes its logs the channel `SysPrd`, short for "System In Production".
- Shows the thread the actor is currently running on,
- Shows the actor the log is running in.
- Shows from which method the log was called.
- Shows the actual message at the end.

However, the first thing we most likely want to change is the log level and timing resolution. This can simply be done on
the Logger object itself. Change the code to

```Scala
object Logger extends ActorLogger, DefaultLoggerProcessing, ProductionLoggerSettings :
  import ActorLogger.{Level,Timing}
  final override def runLevel = Level.Warn
  final override def timing   = Timing.Millis
```
When this is run, we get:
```
Log(  1;  Warn;   #1; 2026-05-23T21:21:00.316; Channel(AppPrd); Thread(pool-1-thread-8); Actor(Pong); Method(PongActor.receive); Pong received Stop)
Log(  2;  Warn;   #2; 2026-05-23T21:21:00.316; Channel(AppPrd); Thread(pool-1-thread-9); Actor(Ping); Method(PingActor.receive); Ping received Stop)
```
So only the log entries with level 'Warn' are shown, and the timing resolution has increased to milliseconds. However, since we are
using `ProductionLoggerSettings` we can only increase the log level, since these settings contain a `fixLevel` parameter set to
`Level.Info`. This means that all lower level log statements (such as `Debug`) were removed from the code at compile time. Should we want to see those we can make use of one of the other predefined settings (`BetaTestLoggerSettings` or `DevelopmentLoggerSettings`) or completely define our own. The latter will be discussed in the section "Advanced setup" below.


#### Explanation of the log levels

We already saw the levels `Info` and `Warn`. In Leucine we have the following levels (in order of importance):
- `Disable`: virtual level to disable all logging,
- `Fatal`: indicates that further processing is unreliable and shutdown is imminent.
- `Error`: severe disturbance in the current task, but system can continue with other tasks.
- `Warn`: indication that something is out of the ordinary, but processing can continue.
- `Info`: to keep the user informed about the systems whereabouts.
- `Beta`: to keep the developer informed about the systems whereabouts.
- `Debug`: to communicate internals of the system for diagnostic purposes.
- `Trace`: to follow the flow of the code for diagnostic purposes.

Compared to standard logging systems, the levels `Disable`, `Beta` and `Trace` maybe new to you. The first can be used to
stop (or eliminate) all logging in the system. This can be handy if the logging statements and communication share the same
channel for example. Or if you want to ship a product with all logging disabled.

Level `Beta` should be seen as `Debug` you want to keep. How often do we have a system with debug information running
in production because it delivers the valuable information needed for further improvement? However, this is in fact misuse of the debug
logging. Therefore we created this level in between `Info` and `Debug`. The idea is that you promote relevant `Debug` logging
to `Beta`, so that you can run the Logger with `BetaTestLoggerSettings`. Regular debug logging is excluded, but the beta level
logs still provide the information needed for system analysis. Then, when the system is production ready, the only thing
that must be done is switch from `BetaTestLoggerSettings` to `ProductionLoggerSettings` to set the compile time level to `Info`.
All logging statements that were `Beta` and below, are thus removed from the code.


#### Transfer logging to an other framework

Although you can use the console for logging, or make your own file appender, it might be that you want to make use of a
standard logging framework. That could be
[Log4J](https://logging.apache.org/log4j/2.x/index.html),
[Logback](https://slf4j.org/index.html) or
[Java Utility Logging](https://docs.oracle.com/en/java/javase/25/core/java-logging-overview.html) for example. Here we
present the example with Log4J were we assume you already have that framework up and running. The only thing that
is needed in this case is to add a point where you hand over the logging from Leucine to Log4J. This could be
done in a sink that accepts the `entry` to process. For example:
```Scala
object Logger extends ActorLogger, DefaultLoggerProcessing, ProductionLoggerSettings :
  import ActorLogger.Entry
  final override def process(entry: Entry) =
  Log4jLogSink.process(entry)

object Log4jLogSink :
  import scala.jdk.CollectionConverters.*
  import org.apache.logging.log4j.{LogManager, Level as L4JLevel}
  import org.apache.logging.log4j.message.SimpleMessage
  import org.apache.logging.log4j.core.LoggerContext
  import org.apache.logging.log4j.core.impl.{ContextDataFactory, Log4jLogEvent}
  import ActorLogger.Entry

  private val loggerName = "<the name of your logger>"
  private def context = LogManager.getContext(false).asInstanceOf[LoggerContext]
  private def config  = context.getConfiguration.getLoggerConfig(loggerName)

  def process(entry: Entry): Unit =
    val level   = L4JLevel.forName(entry.level.l4jName, entry.level.l4jPrio)
    val data    = ContextDataFactory.createContextData(entry.getFields.asJava)
    val message = new SimpleMessage(entry.message)
    val event = Log4jLogEvent
      .newBuilder()
      .setLoggerName(loggerName)
      .setLevel(level)
      .setMessage(message)
      .setThreadName(entry.threadName)
      .setTimeMillis(entry.timestamp / 1000000)
      .setContextData(data)
      .setIncludeLocation(false)
      .build()
    config.log(event)
```
You would further need to set the pattern of which you want to see in your logs in the XML configuration file, for example
```xml
<PatternLayout pattern="L4J(%X{index}; %5level; #%X{counter}; %d; Channel(%X{channel}); Thread(%t); Actor(%X{actor}); %X{kind}(%X{path}); %msg)%n"/>
```
would produce a log like the one above. A
[complete example for Log4J](https://scastie.scala-lang.org/devlaam/rnMaYfopQYaxAGF8ENR8Bg/16)
gives:
```
L4J(1;  INFO; #1; 2026-05-23 23:32:58,619; Channel(AppPrd); Thread(pool-1-thread-5); Actor(Ping); Method(PingActor.receive); Ping received Start)
L4J(2;  INFO; #2; 2026-05-23 23:32:58,619; Channel(SysPrd); Thread(main); Actor(); Method(ActorLogger.start); Logger started.)
L4J(3;  INFO; #3; 2026-05-23 23:32:58,619; Channel(AppPrd); Thread(pool-1-thread-6); Actor(Pong); Method(PongActor.receive); Pong received Ping)
L4J(4;  INFO; #4; 2026-05-23 23:32:58,619; Channel(AppPrd); Thread(pool-1-thread-7); Actor(Ping); Method(PingActor.receive); Ping received Pong)
L4J(5;  WARN; #1; 2026-05-23 23:32:58,622; Channel(AppPrd); Thread(pool-1-thread-8); Actor(Pong); Method(PongActor.receive); Pong received Stop)
L4J(6;  WARN; #2; 2026-05-23 23:32:58,622; Channel(AppPrd); Thread(pool-1-thread-9); Actor(Ping); Method(PingActor.receive); Ping received Stop)
L4J(7;  INFO; #5; 2026-05-23 23:32:58,622; Channel(SysPrd); Thread(main); Actor(); Method(ActorLogger.stop); Logger stopped.)

```
likewise we have a
[complete example for Logback](https://scastie.scala-lang.org/devlaam/rnMaYfopQYaxAGF8ENR8Bg/13)
and a
[complete example for JUL](https://scastie.scala-lang.org/devlaam/rnMaYfopQYaxAGF8ENR8Bg/17).



### Advanced usage

For every day use, setting the level for the logging may be enough for 90% of the use cases. But sometimes, when
we need to focus on a particular issue, you may need more refined tools. That will be discussed below.

#### Postponed construction of the message string.
In most situations the messages in log statements are short, constant strings. However, sometimes there may be
a need to incorporate data in the string, or do a lengthy or time intensive operation for the string. It would
be a waste of resources to do the actual computation if the message will not make it to the log file. This could
be the case for instance if we have a log level that is above the fixLevel but below the runLevel. Or if the
message is blocked otherwise. To postpone the determination of the string to the moment that it has become
certain that the log statement is needed, you can pack it in the `Slow` class. Apart from the described benefit,
this also catches any exceptions that might occur during the message construction.  For example:
```Scala
object Main
  //... code ...
  Logger.debug(Slow(s"The database call gives: ${call.database()}"))
  //... more code ...
```
The framework guarantees the string will be constructed only once, at the latest possible moment.
Note that this is useful mostly for situations that indeed have already some overhead of their own. Since the
packing of the string, use of a lazy val internally etc also brings its own overhead. So for constant strings
or just minimal substitutions, just use the regular variant. For the compile time removal of the log statements
(which includes most, if not all situations) there is no difference.

An other point of attention is that for `Slow` strings, the moment of evaluation is later and from an other
thread. So the construction of the string should contain not contain mutable variables. This side effect is
absent for strings constructed at the spot. So this is the save choice.

#### Runtime filtering of logging
As you have seen each log caries along the actor name and source path. This information is
collected at runtime. To focus your research on a particular problem, you can filter
on this data. To achieve this, implement your own instance of `Filter`. This class should
contain three methods, one for filtering the source path, one for filtering the actor path
(name) and one for filtering on the message contents. For example:
```Scala
object MyFilter extends Filter :
  final def onSource(level: Level, kind: Kind, path: String) = level <= Level.Info || path.contains("receive")
  final def onActor(level: Level, path: String)              = path == "Pong"
  final def onMessage(level: Level, msg: => String)          = msg.contains("!!!")

object Logger extends ActorLogger, DefaultLoggerProcessing, DevelopmentLoggerSettings :
  import ActorLogger.{Level,Timing}
  final override def filter = MyFilter
```
Now, due to the first filter all logs if level `Info` and higher will pass, and then logs of level `Beta` and lower,
if the come from a method called `receive`. The second filter only show log messages that where generated when the
actor `Pong` was active. The last filter will block any message that does not contain the three exclamation marks.
This combination may not be that usable in real life, but it illustrates the idea.

#### The concept of channels
As also was show in the examples is that each log is published into a channel. There are four predefined channels. These are:
`SysPrd`,`SysDvl`, `AppPrd`, `AppDvl`. The first two a reserved for logs that are generated from within Leucine itself,
the second two are
used for the logs in your application. In each we distinguish two kinds: Production (`Prd`) and Development (`Dvl`). The idea is
that the production channels are used for the logging levels `Info` and higher, and the development levels are for `Beta` and
lower. So if you write a log statement `Logger.info("My Message")` this will automatically be published in the `AppPrd`
channel, and likewise, the log statement `Logger.debug("Look into this")` goes in the `AppDvl` channel.

Now, how is all this useful? First of all you can select which channels are actually logged (for how, see below). All application
log statements in channels that are not selected are removed from the code at compile time. Per default the channels
`SysPrd`, `AppPrd`, `AppDvl` are selected. So this implies that, even if you set the level to `Trace` the system
trace logs are stopped. These can be useful (see below) but they are also numerous; you do not want that
in your regular logging, even if you trace calls of your own. In the same way, you can also switch of all
regular logging and just focus on the debug logs by selecting only the channel `AppDvl` and set the level
to `Debug`. Finally, you can define your own channels and add these to the log statement. This will override the
default channel and make a fine grained selection possible. To that end you define:
```Scala
object Logger extends ActorLogger, DefaultLoggerProcessing, ProductionLoggerSettings :
  import ActorLogger.{Level, ShowChannels, Channel}
  import ActorLogger.Channel.{Pass, SysPrd, SysDvl, AppPrd, AppDvl}

  /* Create some separate channels for logging.  */
  case object MyChannel1  extends Channel
  case object MyChannel2  extends Channel

  final val fixLevel = Level.Debug
  final def runLevel = Level.Debug

  /* Experiment here to see the effects of including and excluding channels. */
  final val showChannels = ShowChannels((AppPrd, MyChannel1))

  /* Rest of the settings ... */


object Main:
  Logger.debug(Logger.MyChannel1,"Main Started") // Will be shown, MyChannel1 is in showChannels

  def main(args: Array[String]): Unit =
    Logger.debug("main called") // Will not be shown, since AppDvl is not in showChannels
```
A few remarks to close with, if you want:
-  to shut of all channels, use `ShowChannels(())`. Mark the double brackets! All logging except `Fatal`
will be stopped. The level `Fatal` is technically not published in a channel, but always passes.
- to just one channel to pass, use `ShowChannels((MyChannel1))`
- all channels to pass use, `ShowChannels((Pass))`.

#### In depth look at the levels

#### Manual definition of the settings

#### Manual handling of the processing


#### Actor specific logging


#### Shielding confidential information

#### Incident counting

#### Tracing system calls


#### Unfortunate limitations
All of these machinery comes with some drawbacks as well, for which i did not yet find a solution.
- System logs are not removed at compile time from the framework when unselected by the level or channel. We
ensured that the increase of execution time is as small as it can get, basically just one `if` statement
per log statement, but it makes the code larger. The reason for this limitation is the compiler can only
remove code based on an `inline if` statement if there is a stable path to the condition. This cannot be
created when the setting is done in an object defined by the user.







