Now that the models have been validated, we can load some real world data into them.

For example,
we might define a single [[Bank]] with two [[Shaft]]s - S1 and S2, mark them as in service, set each associated [[Cabin]] at some initial [[Floor]] with
[[Door]]s open or closed, and so forth.  We specify all this in a `.sip` (scenario initial population) file.

We can then feed that sip file into the [popdata](https://github.com/modelint/domain-populate) command, along with the validated domain to generate a domain populated with the real world data.

    % popdata -s mmdb_elevator.ral -c EVMAN_one_bank1.sip -t EVMAN_types.yaml

This commadn single domain database is generated, `EVMAN.ral` in this case. That types yaml file on the end maps a model level type like `Distance` to an implementation type like `float`. That last part is a standin hack that will be replaced by a more powerful type mapping system, but it gets the job done for now.

A _playground_ is a folder containing a single sip file and multiple compatible scenarios.
