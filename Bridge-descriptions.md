#### EVMAN -> TRANS

When EVMAN dispatches a Cabin, it knows the shaft and start and end floor destinations. EVMAN works in discrete, symbolic terms: this Cabin, from that Floor, to that one. TRANS works in continuous physical terms: meters, seconds, m/s². EVMAN names the endpoints and TRANS is responsible for the motion between them.

So EVMAN depends on TRANS to run the motors and manage that motion: computing the acceleration and jerk profile that keeps the ride within the passenger comfort constraints, and supplying the forces required to move the mass of the loaded Cabin along that profile, so that the Cabin arrives safely. EVMAN must be notified when transport is complete, unachievable, or failed. The current location of the cabin, to the nearest floor, must also be provided to EVMAN.  It is assumed that the doors will provide their own internal motor control to open and close. But if, for some reason, the requirements change and the door motors must be driven to open and close, TRANS should assume that service as well.

How TRANS performs its task of is no interest to the EVMAN domain. For example, whether TRANS uses lookup tables or computes motion on the fly or some combination has no impact on the internal workings of, or interaction with, the EVMAN domain.

#### TRANS -> SIO

Communication with the motors and any related sensors or actuators necessary to manage and monitor movement is provided by the SIO domain.

#### UI -> SIO

The ability to activate and deactivate lights and any other physical user announcements is provided by SIO. SIO also detects button presses and any other physical passenger input.

#### UI -> UI Toolkit

The administrative interface is managed with some kind of screen/keyboard interface running in a browser or app. The UI Toolkit provides the various widgets, displays, commands, and user event management to realize this interface. The UI domain defines the user experience in terms of platform independent displays, commands, panels and so forth. If a completely different UI Toolkit is swapped in, the user experience defiend by the UI should not be impacted.

#### EVMAN -> SIO

#### Modeled domains -> MX

#### MX -> Python 3.13


