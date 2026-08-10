### The elevator system domain diagram

_This wiki page is very much under construction — LS 2026-8-10_

We define a high level view of our entire software system not as a hierarchy that breaks down box-in-box style, but as a flat graph of interdependent subject matters called a [domain diagram](https://github.com/modelint/elevator/blob/main/elevator-system/domains/Domain%20Chart.pdf).

One benefit to this approach is that the domain boundaries are relatively unaffected by any platform specific implementation. So as the software architecture and other aspects of the software and hardware design evolve or spin off to multiple products or deployments, the domain chart remains stable.  Other benefits to this approach as well as an entertaining exploration of the elevator domain diagram are detailed [in this video](https://youtu.be/UGGqfCVa5xQ?si=RKYDHeThnvS4VYiR).

A domain represents a distinct subject matter shown in the diagram as a SysML V2 package symbol.



The elevator system is broken down into a set of platform independent domains and dependencies.


The dashed arrow indicates that a domain requires the capabilities of the domain on the arrowhead.

The diagram is organized as four layers and note that the bottom layer is, in fact, platform specific. There are many possible
bottom layers.

Layers are conceptual. Domains are not hierarchical and not really layers.  They are a simply a graph of nodes with directional dependencies.
But they are roughly grouped as layers for descriptive purposes.

The top most layer represents the overall application and is alway a single domain. It represents the business purpose of the system.
In our case this is elevator management. The semantics of this domain have to do with elevator specific terminology like
the relationship between cabins, shafts, floors, doors and so forth. Here you will see behavior like a cabin traveling
to a given floor to service a going up call.

The next layer down consists of multiple general purpose services necessary to support the application and each other. Sometimes these are discovered by factoring them out of the application domain when a general purpose activity is recognized. Often we recognize the need for a service domain from past experience with similar systems.

The third layer down is the model platform or model execution layer. You can think of it as the ultimate general purpose service in the sense that it knows how to execute all of the modeled domains. The semantics of this domain is the modeling language itself.

The final layer consists of realized (already implemented) domains which represent the technology of the target platform. This includes the software necessary to implement the model execution domain.

We use a domain diagram as our big picture. It provides a system breakdown with properties you won't get wth a
traditional box-in-box functional decomposition bleeding into platform specific boundaries. Instead we identify
distinct subject matter. A domain is a coherent, self consistent
set of semantics, information, rules, policies, logic, behavior, synchronization, and computation.

Linear Algebra is an example of a subject matter. It can be implemented as one or more math libraries locally, in the cloud,
wherever, but the subject matter can be defined independently of its packaging and implementation.

Any given domain may be fully, partially, or not modeled at all. A domain may be implemented on single,
or multiple processors, processes, threads, or any other unit of execution.

And while we identify the required domains in a system, we don't necessarily model all of them. We model only where
we make a critical and valuable contribution to our system's development.

I have created a [series of youtube vidoes]() that provide a deeper exploration and explanation of the
ideas above.

