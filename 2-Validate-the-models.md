### 2 Populate the metamodel

Here's where we do some serious validation of the models. By loading the class and state models, and then parsing and loading the action language into the Shlaer-Mellor metamodel, we verify that each domain is internally consistent. And for our example, that will just be a single domain.

All this is accomplished with the [popsystem](https://github.com/modelint/xuml-populate) module.

    % popsystem -s elevator

This module takes all of your xcm and xsm files and attempts to populate them into an empty system repository (a database itself built from the xcm files that define the Shlaer-Mellor metamodel). The output is a single file named: `mmdb_elevator.ral`.

In the process you will need to fix any model inconsistency errors detected.

Once you've succeeded, you know that you have an internally consistent, executable model ready to run.

And now you have a populated system repository holding all of your models in a form where they can be executed.
