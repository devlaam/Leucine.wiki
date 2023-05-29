
## Leucine: A small x-platform actor framework

Welcome! Where to start? See the guide below!
Although every page can be read on its own, each page
may require the knowledge of pages listed before.
So if you are new to (Leucine) actors, it is best to read (or
at least scan) the pages from the start, and for
reference you can dive in at any spot.


Note, these pages are work in process. Expected to be finished before June 15, 2023. These texts
are updated to the latest release as soon as possible.
Every page that is not yet ready carries the label $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
or text $\textcolor{red}{\mbox{\scriptsize{}TO BE COMPLETED}}$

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

### Getting started with different types of Actors
This section contains the short examples of how to use the different types of actors. Start
with the first item to get an introduction in the subject.

* `AcceptActor`: [Receiving your letters from anyone](https://github.com/devlaam/Leucine/wiki/AcceptActor)
* `SelectActor`: [Select specific actors as senders](https://github.com/devlaam/Leucine/wiki/SelectActor)
* `RestrictActor`: [Couple letters to actors](https://github.com/devlaam/Leucine/wiki/RestrictActor)
* `RefuseActor`: [Offloading a single task](https://github.com/devlaam/Leucine/wiki/RefuseActor)
* `WideActor`: [Open to the world](https://github.com/devlaam/Leucine/wiki/WideActor)


### Extending the capabilities of actors
There are several mixins (aids) that extend what an actor is capable of. Most of them are orthogonal and
can be combined at will. Each will slightly increase the footprint and workload of an actor. Usually
that is not a problem, but if large numbers of actors are needed, it is better to only mixin
what you really need.

* `TimingAid`: [Send letters later, or handle I/O](https://github.com/devlaam/Leucine/wiki/TimingAid)
* `FamilyAid`: [Actors within a hierarchical structure](https://github.com/devlaam/Leucine/wiki/FamilyAid)
* `StashAid`: [Save received letters for later processing](https://github.com/devlaam/Leucine/wiki/StashAid)
* `ProtectAid`: [Keep mailboxes of manageable size](https://github.com/devlaam/Leucine/wiki/ProtectAid) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
* `MonitorAid`: [Defining what is traced](https://github.com/devlaam/Leucine/wiki/TimingAid) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$


### Monitoring the actors and lifetime management
Actors are created and destroyed. This can be done manually, by the garbage collector or by
the system. And during the lifetime of an actor a lot can happen. This section discusses the
in and outs of this process.

* `ActorGuard`: [Lifetime management of all actors](https://github.com/devlaam/Leucine/wiki/ActorGuard) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
* `Actor.Stop`: [Different ways to stop an actor](https://github.com/devlaam/Leucine/wiki/ActorStop) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
* `ActorMonitor`: [Trace what the actors are doing](https://github.com/devlaam/Leucine/wiki/ActorMonitor) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$


### Advanced use
Some possibilities of this actor system are not yet discussed and are also not relevant
in every day use. Nevertheless these need to be discussed to be complete.

* `ActorContext`: [Choose from `system,` `emulated` or roll your own](https://github.com/devlaam/Leucine/wiki/ActorContext) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
* `SystemParameters`: [Use `DefaultParameters` of roll your own](https://github.com/devlaam/Leucine/wiki/SystemParameters) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$


### Tips, tricks and limitations
Putting this library to good use sometimes is, also for me as author, a challenge. In this part
some tips and tricks and limitations will be collected over due time for all to benefit.
I welcome your experiences as well.

* [Actors in disguise](https://github.com/devlaam/Leucine/wiki/Disguise) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
* [Unhandled messages](https://github.com/devlaam/Leucine/wiki/Unhandled) $\textcolor{red}{ ^\mbox{\scriptsize{}TBC}}$
