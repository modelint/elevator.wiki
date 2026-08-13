EVMAN is modeled as a single subsystem so we have only one class model in a file named `elevator.xcm`.

The following command uses the [flatland](https://github.com/modelint/flatland) module to both parse the text class model file and output a class diagram.

    % flatland -m elevator.xcm -l elevator_xUML.mls -d elevator.svg

 The `elevator_xUML.mls` (model layout sheet) text file specifies the desired notation, layout, and styles.

There are several state models in `.xsm` (executable state model) files similarly processed.

Flatland only parses what it needs to draw the state model diagrams. The action language appears as text, so flatland prints it unparsed. 

Using the [state model parser](https://github.com/modelint/xsm-parser) standalone, you can also generate some nice markdown state tables that illustrate and explain what happens when unexpected events arrive in the wrong state.)

    % xsm cabin.xsm -t

So having generated your class and state model diagrams, you know that the models (minus the actions) are expressed in the correct grammar.  But you don't yet know if the aggregate model is internally consistent.  A statement in the action language might reference an undefined attribute or relationship, for example.

We take care of that in the next step where we validate the models as a fully integrated domain.

