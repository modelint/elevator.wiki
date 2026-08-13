Here's an overview of how we can build, validate, and execute the Elevator Case Study system using the open source [Blueprint MBSE toolchain]().

The full documentation is linked above, but here we will do a simple walkthrough.

To simplify things, we are going to assume that the only domain modeled so far is the most important one, the Elevator Management domain (EVMAN). We'll rely on our model debugger to stub out interfaced to its service domains.



### 2 Populate the metamodel

Here's where we do some serious validation of the models. By loading the class and state models, and then parsing and loading the action language into the Shlaer-Mellor metamodel, we verify that each domain is internally consistent. And for our example, that will just be a single domain.

All this is accomplished with the [popsystem](https://github.com/modelint/xuml-populate) module.

    % popsystem -s elevator

This module takes all of your xcm and xsm files and attempts to populate them into an empty system repository (a database itself built from the xcm files that define the Shlaer-Mellor metamodel). The output is a single file named: `mmdb_elevator.ral`.

In the process you will need to fix any model inconsistency errors detected.

Once you've succeeded, you know that you have an internally consistent, executable model ready to run.

And now you have a populated system repository holding all of your models in a form where they can be executed.

### 3 Load real world data

Now we need to load some application specific data into those models. For example,
we might define two Shafts - S1 and S2, mark them as inservice, set each associated Cabin at some initial floor with
doors open or closed, and so forth.  We specify all this in yet another human readable text file.
The .sip file (scenario initial population) provides the information.

But we also need to define one or more scenarios we want to run against this initial population.

We do this with a .yaml file.

    % popdata -s mmdb_elevator.ral -c EVMAN_one_bank1.sip -t EVMAN_types.yaml

In this form of the command, only a single domain database is generated, `EVMAN.ral` in this case. That types yaml file on the end maps a model level type like `Distance` to an implementation type like `float`. That last part is a standin hack that will be replaced by a more powerful type mapping system, but it gets the job done for now.

### 4 Execute the models!

Now that we have our elevator management domain repository populated with real world elevator data alongside our models in a separate database we can execute our system interactively using the model debugger (mdb) module which drives the model execution (mx) module.

    % mdb -s elevator -p one_bank_one_shaft -x EVMAN_L_to_3_up -o L3up_sequence.svg -sd elevator





