## `MonitorAid`: Defining what is traced.

**Text compliant with Leucine version 0.4.3**

### Introduction
If the application contains may actors things may behave in an unexpected manner.
In such a situation some insights in the system are required.  But also
during normal operation it is nice to actually see everything runs
as designed. In order to facilitate the user here, the `MonitorAid` is
provided.


#### Mixin `MonitorAid`
If you mixin `MonitorAid` you are (for the moment) obliged to define a MonitorActor.
This instance coordinates the data collection over all actors that participate.
The only local information you may obtain inside the actor is the current
processLoad:
```Scala
  /** Calculate the relative time this actor spend performing processing letters. */
  protected override def processLoad: Double
```
It returns a number between 0 and 1 indicating which fraction of its existence is
spend on processing messages. Typically this number is very small, in the order
0.01 to 0.001.

You may override the `tracing` setting by on of the values: `Disabled`, `Enabled`.
Without overriding it has the value `Default`. This value is only relevant for
actor tracing, and let you opt-in or opt-out for that facility:
```Scala
/**
 * This is the personal setting of tracing. There is a public setting as well.
 * If tracing is active for this actor depends on both settings, in a symmetric manner.
 * There are two levels of tracing. TraceFull and TraceCount. TraceFull traces every
 * message with timestamp and action. This may be memory intensive. TraceCount just
 * counts the messages from sender to receiver per letter. Usually this number is limited.
 * However, both forms should only be used at debugging, since it requires a lot of
 * synchronized operations.
 * If both are Enabled or one is Enabled and the other is Default, the TraceFull is
 * active. In all other cases it is not. TraceCount is active when both are at Default
 * or one of the settings is Enabled. This implies that you can enable/disable
 * the tracing TraceFull here as long as the global tracing is Default or Enabled.
 * Setting this to Disabled will always prohibit tracing TraceFull of this actor,
 * and setting it to Default/Enabled leaves the fate in the hands of the global setting. */
protected def tracing: Tracing = Tracing.Default
```

For all further information, refer to the
[`ActorMonitor` page](https://github.com/devlaam/Leucine/wiki/ActorMonitor).
In the future we want to make it possible to add `MonitorAid` to just one
actor to do a quick scan on its behavior.
