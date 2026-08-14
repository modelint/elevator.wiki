Here's where we do some serious validation of the models. By loading the class and state models, and then parsing and loading the action language into the Shlaer-Mellor metamodel, we verify that each domain is internally consistent.

    % popsystem -s elevator

The [popsystem](https://github.com/modelint/xuml-populate) module takes all of your `.xcm` and `.xsm` files and attempts to populate them into an empty system repository (a database itself built from the `xcm` files that define the [Shlaer-Mellor metamodel](https://github.com/modelint/shlaer-mellor-metamodel).

We say 'attempts' since any inconsistencies in the models will fail with one or more errors that need to be fixed.

Once you've succeeded, you know that you have an internally consistent, executable domain ready to run.

The output is a single file named: `mmdb_<domain>.ral`.

In our case we only have one domain to validate giving us `mmdb_elevator.ral`.

This is a database where the schema is the modeling language as a metamodel (mmdb) where each table is a language element (class, state, action, etc) and the rows are the modeled elevator classes, states, actions, etc.