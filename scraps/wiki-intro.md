
## Key components

This case study begins with the [natural language requirements]()

Natural language requirements are, by their nature, ambiguous, incomplete, self-contradictory, and so forth. We'll
need models to resolve those issues, but plain text serves as a useful and necessary starting point.

[The big picture]()

We use a domain diagram as our big picture. It provides a system breakdown with properites you won't get wth a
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


---

_This intro is currently being revised.  Your patience is appreciated! - LS 2026-08-7_


#### Writing notes

What does an unambiguous, executable, and platform agnostic statement of a system's required behaivor look like?

Purpose: Pedagogical / Demo

(executable, platform independent)


natural languaginformal and limited initial requirements to
an executalbe, platform independent specification
of a

Here we have a complete set of models

How do we model the intended behavior of a system using Shlaer-Mellor Executable UML?

How do you model the behavioral requirements of an
