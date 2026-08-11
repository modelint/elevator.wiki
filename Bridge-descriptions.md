In the context of a specific project as specified on a domain diagram, a domain can make the assumption that another domain will supply services.  These services enable the requiring domain to fullfill its purpose. In the Shlaer-Mellor methodology, this dependency is known as a _bridge_. The requiring domain is often called a _client domain_ with respect to some _service domain_. But this usage of the terms 'client' and 'service' should not be confused with their many implementation definitions. Here we are simply referring to the idea that one domain imposes requirements on another.  In fact, multiple client domains may collectively impose requirements on a common service domain such as the case with the Signal IO (SIO) domain which both in this case study and in many other projects (see [Models to Code](https://www.modelstocode.com)) has its requirements shaped by multiple client domains.

In this sense you can imagine the arrows on the domain diagram showing the flow of requirements originating in the fundamental application domain down through the required services ultimately landing on a specific execution platform.

Here we describe each such dependency represented on the Elevator Case Study [domain diagram](https://github.com/modelint/elevator/blob/main/elevator-system/domains/Domain%20Chart.pdf) in no particular order.

#### EVMAN -> TRANS

When EVMAN dispatches a Cabin, it knows the shaft and the start and end floors. EVMAN works in discrete, symbolic terms: this Cabin, from that Floor, to that one. TRANS works in continuous physical terms: meters, seconds, m/s². EVMAN names the endpoints and TRANS is responsible for the motion between them.

So EVMAN depends on TRANS to run the motors and manage that motion: computing the acceleration and jerk profile that keeps the ride within the passenger comfort constraints, and supplying the forces required to move the mass of the loaded Cabin along that profile, so that the Cabin arrives safely. EVMAN must be notified when transport is complete, unachievable, or failed. The current location of the Cabin, to the nearest floor, must also be provided to EVMAN. It is assumed that the doors will provide their own internal motor control to open and close. But if, for some reason, the requirements change and the door motors must be driven to open and close, TRANS should assume that service as well.

How TRANS performs its task is of no interest to the EVMAN domain. For example, whether TRANS uses lookup tables or computes motion on the fly or some combination has no impact on the internal workings of, or interaction with, the EVMAN domain.

#### EVMAN -> UI

EVMAN depends on UI to make the state of the system visible to passengers and administrators, and to deliver passenger intent back. The division of labor is that EVMAN reports *what happened* and UI decides *how to show it*. EVMAN has no notion of a lamp, a chime, a panel or a screen. It knows that a floor request was serviced or that a Cabin arrived, and it says so. Whether that becomes an extinguished button, a spoken announcement or a line on an administrator's dashboard is entirely UI's business.

That separation is what makes the UI replaceable. Elevator 2 had several UI's built for it over the years, and none of that variation should reach back into EVMAN.

EVMAN announces the following to UI explicitly:

| Event | Parameters | Meaning |
|---|---|---|
| Set destination | dest | A destination has been established for the Cabin |
| Clear floor request | bank, floor, dir | A pending floor request has been serviced and its indicator can be cleared |
| Cabin arrived | shaft, direction | A Cabin has arrived and is available to board, along with the direction it will travel |
| Passing floor | floor | The Cabin has passed a floor, for position display |

A further set of announcements is raised implicitly, on entry to a state, rather than by an explicit action. Entering the Clear stop request state of Accessible Shaft Level notifies UI, as does each state of the Door lifecycle: Door opening, Door open, Door closing and Door closed. The opening and closing announcements go to SIO as well, since the same state entry that tells UI to show motion tells the hardware to produce it.

Note that the inbound half of this bridge, where a passenger's button press becomes a request that EVMAN services, is not yet declared in the domain's external specification. SIO detects the press and UI turns it into a request, but the path from there into EVMAN is described only in prose. That EVMAN later sends Clear floor request implies UI told it about the press to begin with.

#### TRANS -> SIO

Communication with the motors and any related sensors or actuators necessary to manage and monitor movement is provided by the SIO domain.

#### UI -> SIO

The ability to activate and deactivate lights and any other physical user announcements is provided by SIO. SIO also detects button presses and any other physical passenger input.

#### UI -> UI Toolkit

The administrative interface is managed with some kind of screen/keyboard interface running in a browser or app. The UI Toolkit provides the various widgets, displays, commands, and user event management to realize this interface. The UI domain defines the user experience in terms of platform independent displays, commands, panels and so forth. If a completely different UI Toolkit is swapped in, the user experience defined by the UI should not be impacted.

#### EVMAN -> SIO

The open/closed status of the door is detected via sensors and the command to open and close is managed with some sort of actuator. SIO converts detected signals to door status and mediates commands out to the door hardware.

If the door interface hardware changes, SIO insulates EVMAN from any impact. Also SIO removes the need for any polling by EVMAN so that EVMAN is entirely event driven.

#### Modeled domains -> MX

The domains fully or partially modeled with Shlaer-Mellor have their data, synchronization and state behavior, and computations managed and executed by the MX domain.

The MX insulates the models from any platform specific concerns such as the data architecture, run-time execution implementation, operating system, programming language and so forth. So switching the python MX out for an embedded C MX won't require any changes to the models.

#### MX -> Python 3.13

The models can be used with any MX that implements the Shlaer-Mellor metamodel. This case study has been implemented on various MX's over the years, but is currently maintained on the Blueprint MX which is implemented in Python 3.13.


