EVMAN is modeled as a single subsystem so we have only one class model in a file named `elevator.xcm`.

The following command uses the [flatland](https://github.com/modelint/flatland) module to both parse the xcm file and outputs a class diagram in the ddesired notation and layout as specified in the `elevator_xUML.mls` (model layout sheet) text file.

    % flatland -m elevator.xcm -l elevator_xUML.mls -d elevator.svg

There are several lifecycle and one assigner state model in .xsm (executable state model) files. You also use flatland to process each of those files.

Flatland only parses what it needs to draw the diagrams, so it does not parse the action language. But if you've gotten this far, you know that your class and state models parse okay. This provides a limited layer of validation since the parser is only checking for correct grammar within the scope of a single model file. It does not validate the integrity of the interconnected model components.

So at this point you have an xcm file and several xsm files, all parsed with svg or pdf diagrams generated and nice .md markdown state tables that illustrate and explain what happens when unexpected events arrive in the wrong state.