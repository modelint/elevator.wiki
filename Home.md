## Elevator Case Study Wiki

So, what does an unambiguous, executable, and platform agnostic statement of a system's required behavior look like?

That's the objective of this case study.

The example system's purpose is to provide safe, comfortable, and efficient vertical transportation of people and cargo
in 40+ story buildings.

This particular case is chosen so that any related instructional material can put the focus on the analysis and modeling without having to spend a lot of time explaining the system itself. Most of us interact with elevators in everyday life.

### From concept to models

This case study begins with a natural language statement of system behavioral requirements.

On real projects, natural language requirements range from fuzzy concepts in the minds of stakeholders to massive databases of detailed, indexed, and cross-referenced statements.

But in all cases, even carefully regulated medical systems, such requirements are riddled with ambiguity, self-contradiction,
incompleteness, inconsistent levels of detail, intrusive over-specification of the implementation, and so forth.

It doesn't take much modeling of the type I describe to expose these faults.

That said, writing down the requirements is an essential step, but as we'll see with our elevator requirements, we can be more relaxed with the natural language knowing that the models will nail down a solid unambiguous statement of the system.

### The elevator models are executable

You can run the models and see how they behave without writing any programming
language code.  You can build, populate, debug, and run the models just like code
but at a level of abstraction suited to the real world system, not any specific implementation. And here we will 
walk through an open source tool chain to execute the case study models.

### The elevator models are platform independent

There are no assumptions about the computing hardware, operating system,
programming language, programming paradigm, data architecture or anything specific to an implementation.

For example, a synchronization requirement like `The doors may not open while the cabin is in motion` is a 
behavioral requirement that must be implemented regardless of platform or design. Our models both specify
this rule and can drive conformance tests across platforms and platform versions.

### The modeling language

To pull off these two feats, we need a modeling language expressly designed for this purpose. Not a tool, not
a graphical notation, or a standard (though these are important!) but a language.

We're using Shlaer-Mellor in our case study because it achieves our stated goals regardless of what tooling,
notation, or standards you wrap around it.

### The models are AI ready

All of the modeled content is defined as human readable text. We build our models using a simple text editor.
From there we can use open source tools to generate a diagrams in a variety of notations. 
While indispensable for human evaluation, AI doesn't care about your diagrams.

### Enough reading, let's go look at the models

[The initial requirements]()

[The big picture of the system]()

[The elevator models]()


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