## Elevator Case Study Wiki

_This intro is currently being revised.  Your patience is appreciated! - LS 2026-08-6_

This case study proceeds from a natural language statement of system behavioral requirements to a complete
software system specification that is:

- executable
- platform independent

By _executable_, we mean that you can run the models and see how they behave without writing any programming
language code. Tools are available that let you build, populate, debug, and run the models just like code
but at a level of abstraction suited to the real world system, not any specific implementation.

By _platform independent_, we mean that there are no assumptions about the computing hardware, operating system,
programming language, programming paradigm, data architecture or anything specific to an implementation.

For example, a synchronization requirement like `The doors may not open while the cabin is in motion` is a 
behavioral requirement that must be implemented regardless of platform or design. Furthermore, it must be
testable across platforms and platform versions.

This case study consists of:

[The natural language requirements]()

Natural language requirements are, by their nature, ambiguous, incomplete, self-contradictory, and so forth. We'll 
need models to resolve those issues, but plain text serves as a useful and necessary starting point.

[Domain diagram]()

This give us the big picture of our system without using platform specific boundaries or an arbitary box-in-box
functional decomposition. Instead we identify distinct subject matter. A domain is a coherent, self consistent
set of semantics, information, rules, policies, logic, behavior, synchronization, and computation. Any given domain
may be fully, partially, or not modeled at all. A domain may be implemented on a single, or multiple processors, processes,
threads, or any other unit of execution.

The Elevator Case Study fully models the most critical domain, though models do exist fully and in part for the non-modeled
domains. They just aren't yet part of this case study.

I have created a [series of youtube vidoes]() that provide a deeper exploration and explanation of the 
ideas above.

[Models]()

[Analysis notes]()

### The modeling language

Perhaps you are using SysML, Cameo, Magicdraw, UML, or some other standard.

What we are doing here is achievable in or alongside your organization’s existing standards.

Shlaer-Mellor is a way of defining a system that can be expressed in a variety of tools and standards.

What matters is that it guides your models to have certain qualities.


The modeling language is Shlaer-Mellor and when it is expressed as UML (it doesn't have to be) we call it
Shlaer-Mellor Executable UML.

Shlaer-Mellor designed precisely for these purposes.



natural languaginformal and limited initial requirements to 
an executalbe, platform independent specification
of a 

Here we have a complete set of models

How do we model the intended behavior of a system using Shlaer-Mellor Executable UML?

How do you model the behavioral requirements of an