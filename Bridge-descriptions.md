#### EVMAN -> TRANS

When EVMAN dispatches a Cabin, it knows the shaft and start and end floor destinations. It depends on TRANS to run the motors and manage the kinematics necessary to drive the Cabin to its destination safely and under the passenger comfort constraints. EVMAN must be notified when transport is complete, unachievable, or failed. The current location of the cabin, to the nearest floor, must also be provided to EVMAN.  It is assumed that the doors will provide their own internal motor control to open and close. But if, for some reason, the requirements change and the door motors must be driven to open and close, TRANS should assume that service as well.

#### UI -> SIO

#### UI -> UI Toolkit

#### EVMAN -> SIO

#### Modeled domains -> MX

#### MX -> Python 3.13


