EVMAN is modeled as a single subsystem so we have only one class model in a file named `elevator.xcm`.

The following command uses the [flatland](https://github.com/modelint/flatland) module to both parse the text class model file and output a class diagram.

    % flatland -m elevator.xcm -l elevator_xUML.mls -d elevator.svg

 The `elevator_xUML.mls` (model layout sheet) text file specifies the desired notation, layout, and styles.

There are several state models in `.xsm` (executable state model) files similarly processed.

Flatland only parses what it needs to draw the diagrams. The action language appears as text, so flatland prints it unparsed. 

So having generated your class and state model diagrams, you know that the models (minus the actions) are expressed in the correct grammar.  But you don't yet know if the aggregate model is internally consistent.  The action language might be referending an attribute or relationshiop that hasn't been defined, for example. 

So at this point you have an xcm file and several xsm files, all parsed with svg or pdf diagrams generated and nice .md markdown state tables that illustrate and explain what happens when unexpected events arrive in the wrong state.