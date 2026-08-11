The Transport domain is responsible for moving a physical load along an axis from one location to another.

This domain does not care whether the load is an elevator cabin, a robot or a refrigerator. It just moves the stuff and doesn't ask questions. More specifically, it plans and executes the motion: it computes the kinematic profile — velocity, acceleration, jerk and such — and then the forces required to drive the load along that profile. Mass is part of the picture, which is precisely why one domain can move a cabin or a refrigerator. They differ in what it takes to move them, not in how the motion is planned.

Here is an initial conceptual note to give you a sense of what this domain does and how it might work:

[Simple transport concept](https://github.com/modelint/elevator/blob/main/elevator/transport/tn-1-simple-concept.pdf)

And some early model sketches:

[Model sketches](https://github.com/modelint/elevator/blob/main/elevator/transport/model-sketches.pdf)

The important point is that the Transport Domain can be configured to move cabins around, but the domain doesn't know anything about the internal structure or terminology used in the Elevator Management Domain. Mappings do need to be defined such as a correspondence between Cabin and Load instances and Floor and Stop instances.

Furthermore, the Transport Domain knows nothing about any particular brand of motor or sensor. It simply computes forces, accelerations and other physical quantities which the SIO domain can mediate in/out via various types of signals, events and commands. The physics is TRANS's business; binding it to a particular piece of hardware is SIO's.

Everything else is in the [Transport domain folder](https://github.com/modelint/elevator/tree/main/elevator/transport)
