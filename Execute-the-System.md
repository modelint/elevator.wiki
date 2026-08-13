Here's an overview of how we can build, validate, and execute the Elevator Case Study system using the open source [Blueprint MBSE toolchain]().

The full documentation is linked above, but here we will do a simple walkthrough.

To simplify things, we are going to assume that the only domain modeled so far is the most important one, the Elevator Management domain (EVMAN). We'll rely on our model debugger to stub out interfaced to its service domains.





### 4 Execute the models!

Now that we have our elevator management domain repository populated with real world elevator data alongside our models in a separate database we can execute our system interactively using the model debugger (mdb) module which drives the model execution (mx) module.

    % mdb -s elevator -p one_bank_one_shaft -x EVMAN_L_to_3_up -o L3up_sequence.svg -sd elevator





