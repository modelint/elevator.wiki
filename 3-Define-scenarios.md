Now we need to load some application specific data into those models. For example,
we might define two Shafts - S1 and S2, mark them as inservice, set each associated Cabin at some initial floor with
doors open or closed, and so forth.  We specify all this in yet another human readable text file.
The .sip file (scenario initial population) provides the information.

But we also need to define one or more scenarios we want to run against this initial population.

We do this with a .yaml file.

    % popdata -s mmdb_elevator.ral -c EVMAN_one_bank1.sip -t EVMAN_types.yaml

In this form of the command, only a single domain database is generated, `EVMAN.ral` in this case. That types yaml file on the end maps a model level type like `Distance` to an implementation type like `float`. That last part is a standin hack that will be replaced by a more powerful type mapping system, but it gets the job done for now.

A _playground_ is a folder containing a single sip file and multiple compatible scenarios.
