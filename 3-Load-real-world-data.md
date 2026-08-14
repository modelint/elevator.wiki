Now that the models have been validated, we can load some real world data into them.

For example,
we might define a single [[Bank]] with two [[Shaft]]s - S1 and S2, mark them as in service, set each associated [[Cabin]] at some initial [[Floor]] with
[[Door]]s open or closed, and so forth.  We specify all this in a `.sip` (scenario initial population) file.

But where do we put this data? Using the `mmdb_elevator.ral` database we use the [popdata](https://github.com/modelint/domain-populate) module to generate yet another a database for our domain. In our case it will have a table for each modeled class, Shaft, Cabin, Door, etc. Then the initial population data from the `.sip` file populates the rows of those tables.

Here's the command:

    % popdata -s mmdb_elevator.ral -c EVMAN_one_bank1.sip -t EVMAN_types.yaml

The database is output as `<domain_alias>.ral`, `EVMAN.ral` in this case. That types `.yaml` file tacked on the end maps a model level type like `Distance` to an implementation type like `float`. That last part is somewhat of a cheat that will be replaced by a more powerful type mapping system, but it gets the job done for now.

A _playground_ is a folder containing a single sip file and multiple compatible scenarios.
