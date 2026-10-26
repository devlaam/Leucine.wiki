
## Leucine: A small x-platform actor framework

Welcome! Where to start? See the guide below!
Although every page can be read on its own, each page
may require the knowledge of pages listed before.
So if you are new to (Leucine) actors, it is best to read (or
at least scan) the pages from the start, and for
reference you can dive in at any spot.


Note, these pages are now ready and reflect the state of
art for Leucine version 0.5.x, sometimes with minor differences.
If a new version appears, these texts
will updated to the latest release as soon as possible.
Every page that is under construction or may be outdated carries the
label $\textcolor{red}{ ^\mbox{\scriptsize{}PUC}}$
or text $\textcolor{red}{\mbox{\scriptsize{}PAGE UNDER CONSTRUCTION}}$

### Introduction
Start here if you are new to actors or want to know what the Leucine has to offer.

* [General introduction into Actors.](https://github.com/devlaam/Leucine/wiki/ActorsInGeneral)
* [Actors in detail](https://github.com/devlaam/Leucine/wiki/ActorsInDetail)
* [What makes Leucine special?](https://github.com/devlaam/Leucine/wiki/ActorsInLeucine)

In the following of this documentation the possibilities of Leucine will be discussed by
presenting several examples. These are kept as brief as possible, just to illustrate how
the different capabilities can be used. You can use these as starting point for better solutions.

For all these examples we assume that you have added the
[latest version of Leucine](https://github.com/devlaam/Leucine/releases/) to your libraries (in SBT like this):
```
libraryDependencies += "com.sense2act" %% "leucine" % "<latest-version>"
```
that the packages are imported and that there is a global actor context available
(unless said otherwise). Like this:
```Scala
import s2a.leucine.actors.*

/* Define the default actor context */
given ActorContext = ActorContext.system
```
Note that there other actor contexts possible, but this is the 'default' one. When possible
links to [Scastie](https://scastie.scala-lang.org) are presented, so you may directly run
the code to experiment with.  This all should work as soon as
[this bug](https://github.com/scalacenter/scastie/issues/811#issuecomment-1495495279)
is resolved.

You can also see all code that is covered in the wiki pages on
[github](https://github.com/devlaam/Leucine/tree/master/src/main/scala-all/s2a/leucine/wiki).
To run this directly from the command line in your terminal, clone the whole repository and
change the compile mode in the `build.sbt` file to `Wiki`
```Scala
/* Select one of the possible compiler modes: Demo, Sona, Test or Wiki */
val mode: Mode = Mode.Wiki
```
then start `sbt`, choose your platform (for example with the command `project leucineJVM`) compile and run.
This presents all possible entry points.


### Getting started with different types of Actors
This section contains the short examples of how to use the different types of actors. Start
with the first item to get an introduction in the subject. Start with the last if you come from Akka and
want to see the differences between the two frameworks.

* `AcceptActor`: [Receiving your letters from anyone](https://github.com/devlaam/Leucine/wiki/AcceptActor)
* `SelectActor`: [Select specific actors as senders](https://github.com/devlaam/Leucine/wiki/SelectActor)
* `RestrictActor`: [Restrict receiving letters per actor](https://github.com/devlaam/Leucine/wiki/RestrictActor)
* `RefuseActor`: [Offloading a single task](https://github.com/devlaam/Leucine/wiki/RefuseActor)
* `WideActor`: [Receive any letter from anyone](https://github.com/devlaam/Leucine/wiki/WideActor)


### Extending the capabilities of actors
There are several mixins (aids) that extend what an actor is capable of. Most of them are orthogonal and
can be combined at will. Each will slightly increase the footprint and workload of an actor. Usually
that is not a problem, but if large numbers of actors are needed, it is better to only mixin
what you really need.

* `TimingAid`: [Send letters later, or handle I/O](https://github.com/devlaam/Leucine/wiki/TimingAid)
* `FamilyAid`: [Actors within a hierarchical structure](https://github.com/devlaam/Leucine/wiki/FamilyAid)
* `StashAid`: [Save received letters for later processing](https://github.com/devlaam/Leucine/wiki/StashAid)
* `ProtectAid`: [Keep mailboxes of manageable size](https://github.com/devlaam/Leucine/wiki/ProtectAid)
* `ProcessAid`: [Reading letters with partial functions](https://github.com/devlaam/Leucine/wiki/ProcessAid)
* `StateAid`: [Activate managed state](https://github.com/devlaam/Leucine/wiki/StateAid)
* `MonitorAid`: [Defining what is traced](https://github.com/devlaam/Leucine/wiki/MonitorAid)
* `LogAid`: [Logging without locking](https://github.com/devlaam/Leucine/wiki/LogAid)


### Monitoring the actors and lifetime management
Actors are created and destroyed. This can be done manually, by the garbage collector or by
the system. And during the lifetime of an actor a lot can happen. This section discusses the
in and outs of this process.

* `ActorGuard`: [Lifetime management of all actors](https://github.com/devlaam/Leucine/wiki/ActorGuard)
* `Actor.Stop`: [Different ways to stop an actor](https://github.com/devlaam/Leucine/wiki/ActorStop)
* `Actor.Mail`: [Catch unhandled letters](https://github.com/devlaam/Leucine/wiki/Unhandled)
* `ActorMonitor`: [Trace what the actors are doing](https://github.com/devlaam/Leucine/wiki/ActorMonitor)$\textcolor{red}{\mbox{\scriptsize{}PAGE UNDER CONSTRUCTION}}$


### Advanced use
Some possibilities of this actor system are not yet discussed and are also not relevant
in every day use. Nevertheless these need to be discussed to be complete.

* `ActorContext`: [Choose from `system,` `emulated` or roll your own](https://github.com/devlaam/Leucine/wiki/ActorContext)
* `SystemParameters`: [Use `DefaultParameters` of roll your own](https://github.com/devlaam/Leucine/wiki/SystemParameters)
