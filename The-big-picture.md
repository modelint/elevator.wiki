### The elevator system domain diagram

We define a high level view of our entire elevator software system not as a hierarchy that breaks down box-in-box style, but as a flat graph of interdependent subject matters called a [domain diagram](https://github.com/modelint/elevator/blob/main/elevator-system/domains/Domain%20Chart.pdf).

One benefit to this approach is that the domain boundaries are relatively unaffected by any platform specific implementation. So as the software architecture and other aspects of the software and hardware design evolve or spin off to multiple products or deployments, the domain diagram remains stable.  Other benefits to this approach as well as an entertaining exploration of the elevator domain diagram are detailed [in this video](https://youtu.be/UGGqfCVa5xQ?si=RKYDHeThnvS4VYiR).

#### What is a domain?

A domain is a distinct subject matter with its own specialized vocabulary (information), internally consistent logic, behavior,
synchronization and computation. Linear Algebra is an example of a subject matter. It can be implemented as one or more math libraries locally, in the cloud,
wherever, but the subject matter can be defined independently of its packaging and implementation. You would not expect any change in the implementation to change the semantics or rules of Linear Algebra.

Any given domain may be fully, partially, or not modeled at all. A domain may be realized on single,
or multiple processors, processes, threads, or any other unit of execution.

And while we identify the required domains in a system, we don't necessarily model all of them. We model only where
we make a critical and valuable contribution to our system's development.

Domains, like all Shlaer-Mellor model elements, are non-hierarchical. You cannot define a domain inside a domain.

_Not being able to put a thing inside a thing of the same type might seem counterintuitive, but it's an intentional feature of the methodology, not a bug.  [This video](https://youtu.be/ZE6RQCQlS3U?si=cUwNXrHTO1rWRr9U) discusses the whole systems engineering box-in-box problem._

The diagram uses the SysML v2 package notation to represent a domain.

#### Dependencies between domains

The dashed arrow indicates that a domain requires the capabilities of the domain designated by the arrowhead. For example, the arrow from the UI to the Signal I/O domain indicates that the UI requires the ability to interact with physical lights and buttons via input and output signals in order to interact with passengers. The arrow from the Elevator Management to the Transport domains indicates that a cabin dispatched to some floor requires safe and comfortable motorized transport.

We call this dependency a _bridge_ in the Shlaer-Mellor methodology, represented in the diagram with the SysML v2 dependency notation.

#### Conceptual layers

The diagram is organized as four layers and note that the bottom layer is, in fact, platform specific. There are many possible
bottom layers.

Layers are conceptual. Domains are not hierarchical and not really layers.  They are simply a graph of nodes with directional dependencies.
But they are roughly grouped as layers for descriptive purposes.

The top-most layer represents the overall application and is always a single domain. It represents the business purpose of the system.
In our case this is elevator management. The semantics of this domain have to do with elevator specific terminology like
the relationship between cabins, shafts, floors, doors and so forth. Here you will see behavior like a cabin traveling
to a given floor to service a going up call.

The next layer down consists of multiple general purpose services necessary to support the application and each other. Sometimes these are discovered by factoring them out of the application domain when a general purpose activity is recognized. Often we recognize the need for a service domain from past experience with similar systems.

The third layer down is the model platform or model execution layer. You can think of it as the ultimate general purpose service in the sense that it knows how to execute all of the modeled domains. The semantics of this domain is the modeling language itself.

The final layer consists of realized (already implemented) domains which represent the technology of the target platform. This includes the software necessary to implement the model execution domain.




