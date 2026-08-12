Here's an overview of how we can build, validate, and execute the Elevator Case Study system using the open source [Blueprint MBSE toolchain]().

The full documentation is linked above, but here we will do a simple walkthrough.

To simplify things, we are going to assume that the only domain modeled so far is the most important one, the Elevator Management domain (EVMAN). We'll rely on our model debugger to stub out interfaced to its service domains.

### 1 Parse the model files and generate the diagrams

EVMAN is modeled as a single subsystem so we have only one class model in a file named `elevator.xcm`.

Using the [Flatland]() module, we simultaneously parse the .xcm (executable class model) text and generate a class diagram in the desired notation and layout you specify in your elevator.mls (model layout sheet) text file.

There are several lifecycle and one assigner state model in .xsm (executable state model) files. You also use flatland to process each of those files.

Flatland only parses what it needs to draw the diagrams, so it does not parse the action language. But if you've gotten this far, you know that your class and state models parse okay. This provides a limited layer of validation since the parser is only checking for correct grammar within the scope of a single model file. It does not validate the integrity of the interconnected model components.

### 2 Populate the metamodel

Here's where we do some serious validation of the models. By loading the class and state models, and then parsing and loading the action language into the Shlaer-Mellor metamodel, we verify that each domain is internally consistent. And for our example, that will just be a single domain.

All this is accomplished with the [popsystem](https://github.com/modelint/xuml-populate) module.

This module takes all of your xcm and xsm files and attempts to populate them into an empty system repository (a database itself built from the xcm files that define the Shlaer-Mellor metamodel).

In the process you will need to fix any model inconsistency errors detected.

Once you've succeeded, you know that you have an internally consistent, executable model ready to run.

### 3 Define an initial population



