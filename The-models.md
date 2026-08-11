### Modeling a domain

The exedutable models of a domain are defined as three interconnecting facets:

- a single class model (organized into one or more subsystems)
- a set of synchronized state models
- actions defined in states and class methods

#### Class model

The first facet is a _class model_ which declares the conceptual entities
in the system.
We use a very limited subset of UML _class diagram_
notation to represent the model.
The class model defines classes, their
attributes and the associations between classes.

This typically simplistic overview glides over the fact that fundamental system logic, rules, policies, and
constraints critical to avoiding edge cases are captured in this model.

Each class model is defined in a text file with a .xcm (Executable Class Model) extension.

#### State models

The second facet consists of _state models_ for two distinct purposes. We use state models primarily to
describe the behavior of a class over time. We call these lifecycle state models.
Another kind, assigner state models, defines a single point of control to manage competitive relationships.
This is critical for ensuring that varied concurrency implementations don't break the models.

Each state model is defined in a text file with a .xsm (Executable State Model) extension.

#### Actions

The third facet is _actions_.
Actions give the details of computation and other algorithmic processing.
We express actions using the executable Scrall language.
Actions associated with a state are defined as part of the .xsm file per state.

Common sets of actions that can be invoked from multiple states are organized 
as class methods and defined in a separate method .mtd file.


#### An executable domain

The integrated facets define a complete, executable _domain_ which can be
executed by a model execution platform (Blueprint MX, for our case study).