Here we walk through the steps necessary to parse, validate, specify scenarios, and interactively run the models.

The Elevator Case Study consists of a single modeled application level domain, Elevator Management (EVMAN), and a handful of currently un-modeled service domains.

Fortunately, the model debugger lets us stub out the missing domains so that we can execute a single domain and evaluate it in a simulated context.

We'll use a succession of modules in the open source [Blueprint MBSE toolchain](https://github.com/modelint/blueprint) to move through the steps listed in the wiki sidebar.