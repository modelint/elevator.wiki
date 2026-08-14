Now that we have an executable domain populated with some real world data, we're ready to fire up the [model debugger](https://github.com/modelint/model-debugger) and watch the domain in action running on the Blueprint [model execution](https://github.com/modelint/model-execution) (mx) platform.

We can interact with that domain in one of two modes. We could just fire it up, inject an event and see what happens. But it's usually more useful to define a scenario and then run it. We can configure the scenario so that it pauses for interaction so that we can inspect the domain part way through.

A scenario is defined in a `.yaml` file. There you specify a set of actors and a series of immediate or delayed interactions. You also specify which domains are modeled and which ones are to be stubbed out. The command to start the debugger for an elevator scenario might look like this:


    % mdb -s elevator -p one_bank_one_shaft -x EVMAN_L_to_3_up -o L3up_sequence.svg -sd elevator

-s (system) specifies the system folder, -p (playground) specifies the location of both the .sip and any compatible scenarios, -x (execute) is the selected scenario, -o (output) is the name of the sequence diagram to be output, and -sd selects the theme/style to use when drawing the diagram.


Now that we have our elevator management domain repository populated with real world elevator data alongside our models in a separate database we can execute our system interactively using the model debugger (mdb) module which drives the model execution (mx) module.


