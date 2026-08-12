Here's an overview of how we can build, validate, and execute the Elevator Case Study system using the open source [Blueprint MBSE toolchain]().

The full documentation is linked above, but here we will do a simple walkthrough.

To simplify things, we are going to assume that the only domain modeled so far is the most important one, the Elevator Management domain (EVMAN). We'll rely on our model debugger to stub out interfaced to its service domains.

### 1 Parse the model files and generate the diagrams

EVMAN is modeled as a single subsystem so we have only one class model in a file named `elevator.xcm`.

Using the [Flatland]() module, we simultaneously parse the .xcm (executable class model) text and generate a class diagram in the desired notation and layout you specify in your elevator.mls (model layout sheet) text file.

There are several lifecycle and one assigner state model in .xsm (executable state model) files. You also use flatland to process each of those files.
