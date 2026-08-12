### [[The requirements]]
---

### The System

#### [[The big picture]]

#### [Domain diagram](https://github.com/modelint/elevator/blob/main/elevator-system/domains/Domain%20Chart.pdf)

### The Domains

#### [[Elevator management]]

#### [[Transport]]

#### [[Signal IO]]

#### [[UI]]

#### [[Bridges between domains]]

---

### The Models

### [[Modeling a domain]]

---

## Elevator Management

### Technical Notes

#### [Floor select algorithm](https://github.com/modelint/elevator/blob/main/elevator-system/elevator-management-domain/elevator-subsystem/docs/technical-notes/Floor%20select%20algorithm%20tn_1%20v3_0.pdf)

#### [Bank select algorithm](https://github.com/modelint/elevator/blob/main/elevator-system/elevator-management-domain/elevator-subsystem/docs/technical-notes/tn_6_Bank_select_algorithm.pdf)

---

### [[Elevator Subsystem]]

#### [Elevator Class Diagram](https://github.com/modelint/elevator/blob/main/elevator-system/elevator-management-domain/elevator-subsystem/class-model/elevator.pdf)

#### [Class Model Text](https://github.com/modelint/elevator/blob/main/elevator-system/elevator-management-domain/elevator-subsystem/class-model/elevator.xcm)

#### Classes
+ [[Accessible Shaft Level]]
+ [[Bank]]
+ [[Bank Level]]
+ [[Bottom Bank Level]]
+ [[Building]]
+ [[Cabin]]
+ [[Door]]
+ [[Floor]]
+ [[Floor Service]]
+ [[Middle Bank Level]]
+ [[Shaft]]
+ [[Shaft Level]]
+ [[Top Bank Level]]
+ [[Transfer]]

#### Relationships
+ [[R1]]
+ [[R2]]
+ [[R3]]
+ [[R4]]
+ [[R5]]
+ [[R6]]
+ [[R28]]
+ [[R29]]
+ [[R38]]
+ [[R43]]
+ [[R49]]
+ [[R53]]

---

### State Models

### [Class Collaboration Diagram](https://github.com/modelint/elevator/blob/main/elevator/elevator-management/elevator/collaboration-diagram/class-collaboration-diagram.pdf)

### [State Model Files](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines)

### Generated state diagrams

#### Assigner State Machines

#### [R53/Shaft](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/R53.pdf)

#### Lifecycle State Models

#### [Door](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/door.pdf)

#### [Accessible Shaft Level](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/asl.pdf)

#### [Bank Level](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/bank-level.pdf)

#### [Cabin](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/cabin.pdf)

#### [Floor Service](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/floor-service.pdf)

#### [Transfer](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/state-machines/transfer.pdf)

### Methods

#### [Bank Level](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/methods/bank%20level)

#### [Cabin](https://github.com/modelint/elevator/tree/main/elevator-system/elevator-management-domain/elevator-subsystem/methods/cabin)


---

### [[Execute the System]]

### 1 Load and validate the system
### 2 Define an initial population
### 3 Define a scenario
### 4 Initialize MX via model debugger
### 5 Interactively run scenario
---



### [[Resources]]
