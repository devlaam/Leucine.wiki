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
You can see the code in [action](https://scastie.scala-lang.org/devlaam/rnMaYfopQYaxAGF8ENR8Bg/18)
in Scastie. Observe the following:
- Each entry log is numbered
- Each kind of log is counted separately
- Timing has a resolution of seconds
- Your logs are published in the channel `AppPrd`, short for "Application In Production".
- Leucine publishes its logs the channel `SysPrd`, short for "System In Production".
- Shows the thread the actor is currently running on,
- Shows the actor the log is running in.
- Shows from which method the log was called.
- Shows the actual message at the end.

#### <a name="leveltiming">Changing runLevel and timing</a>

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
So only the log entries with level 'Warn' are shown, and the timing resolution has increased to milliseconds.
However, since we are using `ProductionLoggerSettings` we can only increase the log level, since these settings
contain a `fixLevel` parameter set to `Level.Info`. This means that all lower level log statements (such as `Debug`)
were removed from the code at compile time. Should we want to see those we can make use of one of the other
predefined settings (`BetaTestLoggerSettings` or `DevelopmentLoggerSettings`) or completely define our own.
The latter will be discussed in the section "Advanced setup" below.



#### Explanation of the log levels

We already saw the levels `Info` and `Warn`. In Leucine we have the following levels (in order of importance):
- `Disable`: virtual level to disable all logging.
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


#### Manual definition of the settings

For most applications it is easiest to start with one of the predefined settings traits, such as
`ProductionLoggerSettings`, `BetaTestLoggerSettings`, or `DevelopmentLoggerSettings`. When you need
full control, you can define the settings manually.

A logger must define both compile-time settings and runtime settings. The compile-time settings should
normally be written as `final val`, because the logger uses inline decisions and compile-time folding
to remove unnecessary logging code where possible.

The settings that need to be defined are:

| Setting            | Meaning                                                         | Explanation |
| ------------------ | ----------------------------------------------------------------|-------------|
| `fixLevel`         | Compile-time level. Lower-priority calls are from the code.     | [link](#leveltiming)|
| `runLevel`         | Runtime level. Determines which compiled-in calls are accepted. | [link](#leveltiming)|
| `incidentLevel`    | Level at which entries are counted as incidents in actors.      | [link](#incident)|
| `fullPath`         | Display class/object/method paths instead of concise names.     | [link](#trace)|
| `fullParameters`   | Include method parameters where trace logging supports it.      | [link](#trace)|
| `showConfidential` | Choose confidential or public message text for sensitive logs.  | [link](#confidential)|
| `showChannels`     | Select which channels may publish log statements.               | [link](#channels)|
| `spooling`         | Decide when entries are sent for external processing            | [link](#spooling)|
| `timing`           | Select timestamp precision: Second, millisecond or nanosecond.  | [link](#leveltiming)|
| `filter`           | Runtime filter on source, actor, or message content.            | [link](#filter)|
| `localSettings`    | Allow actors to override log level and timing locally.          | [link](#local)|


For example, this defines a complete set:

```Scala
import scala.concurrent.duration.*
import s2a.leucine.actors.*
import ActorLogger.*
import ActorLogger.Channel.*

trait MyLoggerSettings:

  // Compile-time settings
  final val fixLevel         = Level.Info
  final val fullPath         = false
  final val fullParameters   = false
  final val showConfidential = false
  final val showChannels     = ShowChannels((SysPrd, AppPrd, AppDvl))
  final val spooling         = Spooling.Periodic(size=100, time=1.minute, level=Level.Error)
  final val localSettings    = false
  final val incidentLevel    = Level.Warn

  // Runtime settings
  def runLevel = Level.Info
  def timing   = Timing.Recent
  def filter   = Filter.Pass
```
The meaning of the parameters will be discussed in more detail below.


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
The framework guarantees the string will be constructed no more than once, at the latest possible moment.

Note that this is useful mostly for situations that indeed have already some overhead of their own. Since the
packing of the string, use of a `lazy val` internally etc also brings its own overhead. So for constant strings
or just minimal substitutions, just use the regular variant. Due to the compile time removal of the log statements
(which includes most, if not all, situations when in production) there is no real difference.



#### <a name="filter">Runtime filtering of logging</a>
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
if they come from a method called `receive`. The second filter only show log messages that where generated when the
actor `Pong` was active. The last filter will block any message that does not contain the three exclamation marks.
This combination may not be that usable in real life, but it illustrates the idea.



#### <a name="confidential">Shielding confidential information</a>
Sometimes the most useful diagnostic message contains information that should not appear in production
logs, for example user names, tokens, passwords, etc. `LogAid` supports this by offering logging calls
with two messages: a confidential version and a public version.

When `showConfidential` is set to `true`, the confidential message is used. When it is `false`, the public
message is used. In production, `showConfidential` should normally be false.
```Scala
Logger.info(
  confidentialMesssage = s"Login failed for user=$userName from $ip",
  publicMessage        = s"Login failed for a user from $ip")
```
The same idea is available for beta logging:
```Scala
Logger.beta(
  confidentialMesssage = s"Payment token response: $rawResponse",
  publicMessage        = "Payment token response received")
```
A production setting should look like this:
```Scala
trait MyProductionLoggerSettings:
  final val showConfidential = false
```
During local testing, you could temporarily enable the confidential message:
```Scala
trait MyTestLoggerSettings:
  final val showConfidential = true
```
The important design idea is that both messages are present in the source code, but only one is
selected by the logger settings. This encourages developers to write a safe public message at
the same moment as the detailed confidential one. Prefer this:
```Scala
Logger.info(s"Created session $sessionId for user $userId","Created user session")
```
over this:
```Scala
Logger.info(s"Created session $sessionId for user $userId")
```
The second form is fine for non-sensitive data, but it gives the configuration no opportunity to
hide confidential information.



#### <a name="channels">The concept of channels</a>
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
-  to silence all channels, use `ShowChannels(())`. Mark the double brackets! All logging except `Fatal`
will be stopped. The level `Fatal` is technically not published in a channel, but always passes.
- to just one channel to pass, use `ShowChannels((MyChannel1))`
- all channels to pass use, `ShowChannels((Pass))`.



#### In depth look at log methods
We already saw some examples of log instructions. But there is more under the hood. Let's walk
them trough one by one.

For the `Fatal` log statements you can either send just the message or a message with the
throwable. The same applies to the level `Error`. Here are its signatures:
```Scala
inline def fatal(message: String | Slow): Unit
inline def fatal(message: String | Slow, throwable: Throwable): Unit

inline def error(message: String | Slow): Unit =
inline def error(message: String | Slow, throwable: Throwable): Unit
```
For `Warn` there is just one form:
```Scala
inline def warn(message: String | Slow): Unit
```
and for the level Info and Beta we have the form with the regular message and the one for both
a public and a confidential message:
```Scala
inline def info(message: String | Slow): Unit =
inline def info(confidentialMessage: => String | Slow, publicMessage: => String | Slow): Unit

inline def beta(message: String | Slow): Unit
inline def beta(confidentialMessage: => String | Slow, publicMessage: => String | Slow): Unit
```
Note that for the latter case we have by name parameters since the message that is not used (as set
by the parameter `showConfidential`) is removed from the code. This prohibits the construction, even
if it is a regular string.

For `Debug` we have two possibilities, one with a regular message and one where you can choose the
channel you want to use:
```Scala
inline def debug(message: String | Slow): Unit
inline def debug[CH <: Channel](channel: CH, message: String | Slow): Unit
```

Finally, for `Trace` we have eight possibilities, which stem from three variations; with of without
message, with or without parameters and with or without your own channel:
```Scala
inline def trace(): Unit =
inline def trace(message: String | Slow): Unit =
inline def trace(withParameters: Boolean): Unit =
inline def trace(withParameters: Boolean, message: String | Slow): Unit =
inline def trace[CH <: Channel](channel: CH): Unit =
inline def trace[CH <: Channel](channel: CH, message: String | Slow): Unit =
inline def trace[CH <: Channel](channel: CH, withParameters: Boolean): Unit =
inline def trace[CH <: Channel](channel: CH, withParameters: Boolean, message: String | Slow): Unit =
```
The parameter `withParameters` overrides the general setting of `fullParameters`, which can be handy
to locally get some more information without flooding the log with parameters on all trace calls.




#### The ordering of log statements
A small but important note on the order of log statements. Although every entry has an index, which is based on
an atomic long counter, this only guarantees the order in which the log statements themselves were created.
You should not draw conclusions on the order of the code surrounding these. Example:

```Scala
class First extends AcceptActor(First), LogAid(Logger):

  def receive(letter: Letter, sender: Sender): Unit =
    Logger.info("First.1")
    actF1()
    Logger.info("First.2")
    actF2()
    Logger.info("First.3")


class Second extends AcceptActor(Second), LogAid(Logger):

  def receive(letter: Letter, sender: Sender): Unit =
    Logger.info("Second.1")
    actS1()
    Logger.info("Second.2")
    actS2()
    Logger.info("Second.3")
```
If you receive the following log statements (made shorter):
```
1. First.1
2. Second.1
3. First.2
4. First.3
5. Second.2
6. Second.3
```
there are many possible orders that explain this. For example: `actF1`,`actS1`,`actF2`,`actS2` would fit,
but also `actF1`,`actF2`,`actS1`,`actS2` and even `actS1`,`actF1`,`actF2`,`actS2`. The only certainty
here is that `actF2` precedes `actS2` (apart from the ordering within the same actor).


#### <a name="spooling">Manual handling of the processing</a>
LogAid separates the creation of log entries from their final processing. This keeps actors fast: they can
collect entries locally, while the actual transfer to the console, a file, a database, or an external logging
framework can happen later.

The simplest processing implementation is to print every entry:
```Scala
trait ConsoleLoggerProcessing:
  import ActorLogger.Entry

  def process(entry: Entry): Unit     = println(entry)
  def appFatal(message: String): Unit = println(s"FATAL event in application: $message")
  def sysFatal(message: String): Unit = println(s"FATAL event in actor framework: $message")
```
This is actually what happens in the `DefaultLoggerProcessing`. Above, we already gave some examples how to change
this in case you want to reroute the logs to your own logging framework.

For more control you may want to implement your own `spool`. Spooling retrieves the entries that have been collected
so far and passes them to `process`. There are basically two options. Write your own spooler from scratch, or use one
of the available ones. These are `simpleSpool`, `sortedSpool` and `stichedSpool`, all located in the `ActorLogger` object.

The `simpleSpool` spooler just passes the log statements received so far to the process, in the order that they were received.
Due to the asynchronicity of the execution, this can be pretty mixed up. You can use the `index` variable of the
entry to sort if you want. If you pass the log statements to you own logger that is capable of doing this, `simpleSpool`
maybe the right choice for you.

The `sortedSpool` spooler sorts whatever statements are in the buffer, but this may still give rise to some gaps
at the edges. Depending on your situation, this may or may not be acceptable. The advantage is that the logs
are mostly ordered, and not delayed for a long time if you have set higher spool intervals.

The last option is `stichedSpool`. This spooler will only forward the logs in strict order. As soon as a gap
threatens, those logs are delayed until the next spool. This should result in the logs being in strict order
with respect to their index. However, internally there is a maximum gap size of ten times the spooling size.
For all normal situations this should be more than enough, but if the internal buffer is full, logs are flushed
to `process` anyway.

Since retrieval empties the internal collections, `spool` should be protected
against concurrent entry, for example:

```Scala
trait MyLoggerProcessing:
  import ActorLogger.Entry
  import LogHolder.Hold

  // Protection for spooling
  private object spoolGuard

  // Reference to the the log data.
  def retrieve(): Hold[List[Entry]]

  // Use the simple spooler:
  def spool(completed: Boolean): Unit = spoolGuard.synchronized { ActorLogger.simpleSpool(retrieve(), process) }

  // Couple your external logger:
  def process(entry: Entry): Unit     = myExternalLogger.write(entry.getFields)
  def appFatal(message: String): Unit = myExternalLogger.writeCritical("application", message)
  def sysFatal(message: String): Unit = myExternalLogger.writeCritical("leucine", message)
```
When you define your own spooler, it is also possible to integrate the spooler and process() into one method.



#### <a name="actorlocal">Actor specific logging</a>
When an actor mixes in `LogAid`, logging becomes actor-aware. The actor gets its own local log holder while it is executing.
This has three advantages:

1. log collection is faster, because entries can be collected locally during actor execution;
2. entries know in which actor they were created;
3. incidents can be counted per actor.

A simple actor using logging could look like this:

```Scala
class Calculator(name: String) extends AcceptActor(Calculator, name), LogAid(Logger):

  def receive(letter: Letter, sender: Sender): Unit =
    Logger.trace()
    Logger.info(s"Handling $letter")

    try
      val result = doWork(letter)
      Logger.debug(s"Calculation resulted in $result")
      Sender ! result
    catch
      case e: Exception => Logger.error("Calculation failed", e)
```
with the `runLevel` set to `Info` the `trace` and `debug` calls are ignored. But if you want to inspect this actor and set
the `runLevel` to `Trace` you might be overwhelmed by debug and trace info from other parts of the code.
The solution is to locally set the level of logging to an other value.
When `localSettings` is enabled in the logger settings, an actor can change its own logging level and timing.
This is useful when one actor is misbehaving and you want to zoom in without making the whole system verbose.

```Scala
class Calculator(name: String) extends AcceptActor(Calculator, name), LogAid(Logger):

  // Enable detailed logging only for this actor.
  logSettings(
    level  = ActorLogger.Level.Trace,
    timing = ActorLogger.Timing.Nanos )

  def receive(letter: Calculator.Letter, sender: Sender): Unit =
    // more code
```

Only call `logSettings` from the actor constructor or while the actor is handling a message. Do not call it from outside the
actor or from a future, because the setting belongs to the actor’s local execution context.

If `localSettings` is false, calls to `logSettings` are ignored. This is useful in production when the logger configuration
must be uniform across the whole application.

```Scala
trait ProductionSettings:
  final val localSettings = false

trait DevelopmentSettings:
  final val localSettings = true
```

Without the mixin `LogAid`, logging calls can still be made, but they do not benefit from the same actor-local collection
and actor-specific incident reporting. Therefore, actors that produce logs should normally mix in `LogAid`. Note that the
fixLevel supersedes any local setting. So you cannot bring `Info` logs back by setting the local level to `Info` when the
fixLevel is `Warn`.



#### <a name="incident">Incident counting</a>
LogAid distinguishes between ordinary log entries and incidents. An incident is any entry at or above the
configured incidentLevel. For example, with:
```Scala
final val incidentLevel = ActorLogger.Level.Warn
```
all warn, error, and fatal entries are counted as incidents. info, beta, debug, and trace entries are not.

Incident counting is useful because it gives a compact health indication for an actor. A log file may contain
many informational messages, but the incident count answers a simpler question: "Did anything happen here
that deserves attention?"

```Scala
trait MyLoggerSettings:
  final val incidentLevel = ActorLogger.Level.Warn
```
Then, inside an actor:
```Scala
def receive(letter: Worker.Letter, sender: Sender): Unit = letter match
  case Worker.ValidJob(job)         => Logger.info(s"Accepted job ${job.id}")
  case Worker.SuspiciousJob(job)    => Logger.warn(s"Suspicious job ${job.id}")
  case Worker.BrokenJob(job,cause)  => Logger.error(s"Broken job ${job.id}",cause)
```
In this example, the `ValidJob` message is logged but not counted as an incident. The `SuspiciousJob` and `BrokenJob`
messages are both counted. The count is maintained by the local log holder of the actor. It is not cleared
every time logs are spooled. It represents the incidents seen during the lifetime of that actor. This makes
it suitable for monitoring actor health rather than just counting the number of entries in the last spool batch.

For development, you can lower the threshold if you want to treat more events as incidents:
```Scala
final val incidentLevel = ActorLogger.Level.Info
```
For production, `Warn` is usually a good default: it ignores normal operational messages but counts anything unusual.



#### <a name="trace">Tracing system calls</a>
We already saw that it is possible to define tracing methods in your code with the `log.trace()`
method and the `runLevel` and `fixLeve` set to `Trace`. Leucine itself has also defined `log.trace()`
methods on almost all its internal actor calls. This gives the user the possibility to see what is
happening under the hood of the framework. However, normally you do not see these statements appear
in your log file, even not when the levels are set to `Trace`. The reason is that this would flood
you file to much and would cause way to much overhead. But how are they hidden? The trick here is
that these messages are published in the channel `SysDvl`. A channel that is usually deactivated.
Let's activate that in the original example and see what happens. So we have:

```Scala
trait SystemTraceLoggerSettings:

  // Compile-time settings
  final val fixLevel         = Level.Trace  // Set to Trace!
  final val fullPath         = true
  final val fullParameters   = true
  final val showConfidential = false
  final val showChannels     = ShowChannels((SysPrd, SysDvl, AppPrd, AppDvl))  // Added SysDvl
  final val spooling         = Spooling.Periodic(size=20, time=5.seconds, level=Level.Error)
  final val localSettings    = false
  final val incidentLevel    = Level.Warn

  // Runtime settings
  def runLevel = Level.Trace // Set to Trace!
  def timing   = Timing.Nanos
  def filter   = Filter.Pass
```
Here we set `fullParameters` to true, this make the trace call to incorporate the
parameters and values that were found in the preceding call. With the `fullPath` parameter
to true the complete class/method path of each class is used instead of just the class/method
name.

With the ping-pong program from above this results in:
```
Log(  1; Trace;   #1; 2026-06-01T18:10:10.856010695; Channel(SysDvl); Thread(sbt-bg-threads-1); Class(s2a.leucine.actors.BareActor()); null/Start)
Log(  2; Trace;   #2; 2026-06-01T18:10:10.857572248; Channel(SysDvl); Thread(sbt-bg-threads-1); Method(s2a.leucine.actors.BareActor.initComplete()); Ping/Start)
Log(  3; Trace;   #3; 2026-06-01T18:10:10.860393141; Channel(SysDvl); Thread(sbt-bg-threads-1); Class(s2a.leucine.actors.BareActor()); null/Start)
Log(  4; Trace;   #4; 2026-06-01T18:10:10.861100386; Channel(SysDvl); Thread(sbt-bg-threads-1); Method(s2a.leucine.actors.BareActor.initComplete()); Pong/Start)
Log(  5; Trace;   #6; 2026-06-01T18:10:10.861774796; Channel(SysDvl); Thread(pool-65-thread-1); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Ping/Start)
Log(  6; Trace;   #5; 2026-06-01T18:10:10.861774796; Channel(SysDvl); Thread(pool-65-thread-2); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Pong/Start)
Log(  7; Trace;   #7; 2026-06-01T18:10:10.861795979; Channel(SysDvl); Thread(sbt-bg-threads-1); Method(s2a.leucine.actors.ControlActor.sendEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@17102e46)); Ping/Start, letter=Start, sender=Pong)
Log(  8; Trace;   #8; 2026-06-01T18:10:10.862099931; Channel(SysDvl); Thread(pool-65-thread-1); Method(s2a.leucine.actors.ProcessActor.processInit()); Ping/Start)
Log(  9; Trace;   #9; 2026-06-01T18:10:10.862115351; Channel(SysDvl); Thread(pool-65-thread-2); Method(s2a.leucine.actors.ProcessActor.processInit()); Pong/Start)
Log( 10; Trace;  #10; 2026-06-01T18:10:10.862637454; Channel(SysDvl); Thread(pool-65-thread-3); Method(s2a.leucine.actors.ProcessActor.processLoop(init=true)); Pong/Play)
Log( 11; Trace;  #11; 2026-06-01T18:10:10.862692608; Channel(SysDvl); Thread(pool-65-thread-4); Method(s2a.leucine.actors.ProcessActor.processLoop(init=true)); Ping/Play)
Log( 12; Trace;  #12; 2026-06-01T18:10:10.862970334; Channel(SysDvl); Thread(pool-65-thread-3); Method(s2a.leucine.actors.ProcessActor.processExit(dropped=List())); Pong/Play)
Log( 13; Trace;  #13; 2026-06-01T18:10:10.863395051; Channel(SysDvl); Thread(sbt-bg-threads-1); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Ping/Play)
Log( 14; Trace;  #14; 2026-06-01T18:10:10.863562965; Channel(SysDvl); Thread(pool-65-thread-4); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@17102e46)); Ping/Play letter=Start sender=Pong)
Log( 15;  Info;   #1; 2026-06-01T18:10:10.864159237; Channel(AppPrd); Thread(pool-65-thread-4); Actor(Ping); Method(first.PingActor.receive); Ping received Start)
Log( 16;  Info;   #2; 2026-06-01T18:10:10.864178985; Channel(SysPrd); Thread(sbt-bg-threads-1); Method(s2a.leucine.actors.ActorLogger.start); Logger started.)
Log( 17; Trace;  #15; 2026-06-01T18:10:10.864583274; Channel(SysDvl); Thread(pool-65-thread-4); Actor(Ping); Method(s2a.leucine.actors.ControlActor.sendEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@2bbdb31c)); Pong/Pause, letter=Ping, sender=Ping)
Log( 18; Trace;  #16; 2026-06-01T18:10:10.864621115; Channel(SysDvl); Thread(pool-65-thread-4); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Pong/Pause)
Log( 19; Trace;  #17; 2026-06-01T18:10:10.864655654; Channel(SysDvl); Thread(pool-65-thread-4); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processPlay(reset=true)); Pong/Pause
Log( 20; Trace;  #18; 2026-06-01T18:10:10.865132607; Channel(SysDvl); Thread(pool-65-thread-5); Method(s2a.leucine.actors.ProcessActor.processLoop(init=false)); Pong/Play)
Log( 21; Trace;  #19; 2026-06-01T18:10:10.865189876; Channel(SysDvl); Thread(pool-65-thread-5); Actor(Pong); Method(s2a.leucine.actors.ProcessActor.processEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@2bbdb31c)); Pong/Play letter=Ping sender=Ping)
Log( 22; Trace;  #20; 2026-06-01T18:10:10.865590954; Channel(SysDvl); Thread(pool-65-thread-4); Method(s2a.leucine.actors.ProcessActor.processExit(dropped=List())); Ping/Play)
Log( 23;  Info;   #3; 2026-06-01T18:10:10.865790663; Channel(AppPrd); Thread(pool-65-thread-5); Actor(Pong); Method(first.PongActor.receive); Pong received Ping)
Log( 24; Trace;  #21; 2026-06-01T18:10:10.866226606; Channel(SysDvl); Thread(pool-65-thread-5); Actor(Pong); Method(s2a.leucine.actors.ControlActor.sendEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@58d5e373)); Ping/Pause, letter=Pong, sender=Pong)
Log( 25; Trace;  #22; 2026-06-01T18:10:10.866271069; Channel(SysDvl); Thread(pool-65-thread-5); Actor(Pong); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Ping/Pause)
Log( 26; Trace;  #23; 2026-06-01T18:10:10.866299481; Channel(SysDvl); Thread(pool-65-thread-5); Actor(Pong); Method(s2a.leucine.actors.ProcessActor.processPlay(reset=true)); Ping/Pause
Log( 27; Trace;  #24; 2026-06-01T18:10:10.866464368; Channel(SysDvl); Thread(pool-65-thread-5); Method(s2a.leucine.actors.ProcessActor.processExit(dropped=List())); Pong/Play)
Log( 28; Trace;  #25; 2026-06-01T18:10:10.866524946; Channel(SysDvl); Thread(pool-65-thread-6); Method(s2a.leucine.actors.ProcessActor.processLoop(init=false)); Ping/Play)
Log( 29; Trace;  #26; 2026-06-01T18:10:10.866571521; Channel(SysDvl); Thread(pool-65-thread-6); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@58d5e373)); Ping/Play letter=Pong sender=Pong)
Log( 30;  Info;   #4; 2026-06-01T18:10:10.866599838; Channel(AppPrd); Thread(pool-65-thread-6); Actor(Ping); Method(first.PingActor.receive); Ping received Pong)
Log( 31; Trace;  #27; 2026-06-01T18:10:10.866993427; Channel(SysDvl); Thread(pool-65-thread-6); Actor(Ping); Method(s2a.leucine.actors.ControlActor.sendEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@1e50b49f)); Pong/Pause, letter=Stop, sender=Ping)
Log( 32; Trace;  #28; 2026-06-01T18:10:10.867034302; Channel(SysDvl); Thread(pool-65-thread-6); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Pong/Pause)
Log( 33; Trace;  #29; 2026-06-01T18:10:10.867063536; Channel(SysDvl); Thread(pool-65-thread-6); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processPlay(reset=true)); Pong/Pause
Log( 34; Trace;  #30; 2026-06-01T18:10:10.867206560; Channel(SysDvl); Thread(pool-65-thread-6); Method(s2a.leucine.actors.ProcessActor.processExit(dropped=List())); Ping/Play)
Log( 35; Trace;  #31; 2026-06-01T18:10:10.867300376; Channel(SysDvl); Thread(pool-65-thread-7); Method(s2a.leucine.actors.ProcessActor.processLoop(init=false)); Pong/Play)
Log( 36; Trace;  #32; 2026-06-01T18:10:10.867346215; Channel(SysDvl); Thread(pool-65-thread-7); Actor(Pong); Method(s2a.leucine.actors.ProcessActor.processEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@1e50b49f)); Pong/Play letter=Stop sender=Ping)
Log( 37; Trace;  #33; 2026-06-01T18:10:10.867384627; Channel(SysDvl); Thread(pool-65-thread-7); Actor(Pong); Method(s2a.leucine.actors.ControlActor.sendEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@14d5cc33)); Ping/Pause, letter=Stop, sender=Pong)
Log( 38; Trace;  #34; 2026-06-01T18:10:10.867418563; Channel(SysDvl); Thread(pool-65-thread-7); Actor(Pong); Method(s2a.leucine.actors.ProcessActor.processTrigger(coreTask=true)); Ping/Pause)
Log( 39; Trace;  #35; 2026-06-01T18:10:10.867450907; Channel(SysDvl); Thread(pool-65-thread-7); Actor(Pong); Method(s2a.leucine.actors.ProcessActor.processPlay(reset=true)); Ping/Pause
Log( 40;  Warn;   #1; 2026-06-01T18:10:10.867606158; Channel(AppPrd); Thread(pool-65-thread-7); Actor(Pong); Method(first.PongActor.receive); Pong received Stop)
Log( 41; Trace;  #36; 2026-06-01T18:10:10.867704482; Channel(SysDvl); Thread(pool-65-thread-8); Method(s2a.leucine.actors.ProcessActor.processLoop(init=false)); Ping/Play)
Log( 42; Trace;  #37; 2026-06-01T18:10:10.867755322; Channel(SysDvl); Thread(pool-65-thread-8); Actor(Ping); Method(s2a.leucine.actors.ProcessActor.processEnvelope(envelope=s2a.leucine.actors.BareActor$Envelope@14d5cc33)); Ping/Play letter=Stop sender=Pong)
Log( 43;  Warn;   #2; 2026-06-01T18:10:10.867781323; Channel(AppPrd); Thread(pool-65-thread-8); Actor(Ping); Method(first.PingActor.receive); Ping received Stop)
Log( 44; Trace;  #38; 2026-06-01T18:10:10.867819828; Channel(SysDvl); Thread(pool-65-thread-7); Actor(Pong); Method(s2a.leucine.actors.ControlActor.stop(value=Direct)); Pong/Play)
Log( 45; Trace;  #39; 2026-06-01T18:10:10.867970732; Channel(SysDvl); Thread(pool-65-thread-8); Actor(Ping); Method(s2a.leucine.actors.ControlActor.stop(value=Direct)); Ping/Play)
Log( 46; Trace;  #40; 2026-06-01T18:10:10.868093456; Channel(SysDvl); Thread(pool-65-thread-7); Actor(Pong); Method(s2a.leucine.actors.ControlActor.stopWith(finish=false)); Pong/Play)
Log( 47; Trace;  #41; 2026-06-01T18:10:10.868143051; Channel(SysDvl); Thread(pool-65-thread-8); Actor(Ping); Method(s2a.leucine.actors.ControlActor.stopWith(finish=false)); Ping/Play)
Log( 48; Trace;  #42; 2026-06-01T18:10:10.868299863; Channel(SysDvl); Thread(pool-65-thread-7); Method(s2a.leucine.actors.ProcessActor.processExit(dropped=List())); Pong/Stop)
Log( 49; Trace;  #43; 2026-06-01T18:10:10.868326476; Channel(SysDvl); Thread(pool-65-thread-8); Method(s2a.leucine.actors.ProcessActor.processExit(dropped=List())); Ping/Stop)
Log( 50; Trace;  #44; 2026-06-01T18:10:10.868353681; Channel(SysDvl); Thread(pool-65-thread-7); Method(s2a.leucine.actors.ProcessActor.processStop(dropped=List(),finish=false)); Pong/Stop)
Log( 51; Trace;  #45; 2026-06-01T18:10:10.868369015; Channel(SysDvl); Thread(pool-65-thread-8); Method(s2a.leucine.actors.ProcessActor.processStop(dropped=List(),finish=false)); Ping/Stop)
Log( 52; Trace;  #46; 2026-06-01T18:10:10.869040406; Channel(SysDvl); Thread(pool-65-thread-9); Method(s2a.leucine.actors.ProcessActor.processTerminate(complete=true)); Ping/Stop)
Log( 53; Trace;  #47; 2026-06-01T18:10:10.869066570; Channel(SysDvl); Thread(pool-65-thread-10); Method(s2a.leucine.actors.ProcessActor.processTerminate(complete=true)); Pong/Stop)
Log( 54;  Info;   #5; 2026-06-01T18:10:11.874537054; Channel(SysPrd); Thread(sbt-bg-threads-1); Method(s2a.leucine.actors.ActorLogger.stop); Logger stopped.)
```



### Unfortunate limitations
All of these machinery comes with some drawbacks as well, for which i did not yet find a solution.
- System logs are not removed at compile time from the framework when unselected by the level or channel. We
ensured that the increase of execution time is as small as it can get, basically just one `if` statement
per log statement, but it makes the code larger. The reason for this limitation is the compiler can only
remove code based on an `inline if` statement if there is a stable path to the condition. This cannot be
created when the setting is done in an object defined by the user.

