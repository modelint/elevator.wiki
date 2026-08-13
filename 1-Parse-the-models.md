### 1 Parse the model files and generate the diagrams

EVMAN is modeled as a single subsystem so we have only one class model in a file named `elevator.xcm`.

Using the [Flatland]() module, we simultaneously parse the .xcm (executable class model) text and generate a class diagram in the desired notation and layout you specify in your elevator.mls (model layout sheet) text file.

    % flatland -m elevator.xcm -l elevator_xUNL.mls -d elevator.svg

There are several lifecycle and one assigner state model in .xsm (executable state model) files. You also use flatland to process each of those files.

Flatland only parses what it needs to draw the diagrams, so it does not parse the action language. But if you've gotten this far, you know that your class and state models parse okay. This provides a limited layer of validation since the parser is only checking for correct grammar within the scope of a single model file. It does not validate the integrity of the interconnected model components.

So at this point you have an xcm file and several xsm files, all parsed with svg or pdf diagrams generated and nice .md markdown state tables that illustrate and explain what happens when unexpected events arrive in the wrong state.