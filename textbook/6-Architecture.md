## N-Tier Architecture
> This architecture arranges the system components into a number of relatively
independent, loosely coupled layers. Each layer has a well-defined functionality

## Docks Architecture
Docks Architecture follows a 3-tier architecture design with the following at each level;
- The user interface/ GUI
- The Docks API and Database
- The Docker API/ Docker itself.

### The GUI
The part that the user will be exposed too, it will be responsible for initializing and
sending events to the Docks API. It will also be responsible for displaying information
to the user about all the relevant components in the Docker Swarm ie: containers, networks

### The Docks API
Will be a wrapper for the Docker API sending the events received from the GUI to Docker
itself, but before doing so checking that the request has the correct authority. To do this
it will make a request to the database which stores information that defines what a user can
and cannot do. If the request can be processed it is sent through to Docker API.

### Docker API
Actual Docker API will perform the request and return data to the Docks API which will then
update the GUI.


**NB!!!** Remember that all communication between levels is executed through the Pipe-and-Filter.

### Pipe-and-Filter
> The pipe-and-filter consists of a series of programs called filters, interconnected by
data streams, called pipes, in a pipe line fashion. The output of one executable program is piped
to the next.        


## System Types
> The type of system significantly influences the modeling analysis, design, implementation,
and  testing of a system. The following are four types of commonly seen systems.
- Interactive subsystems
- Event-driven subsystems
- Transformational subsystem
- Database subsystem

### Interactive subsystems
> - The system has to process and respond to each request from the actor.
> - Interaction begins and ends with actor, often only one and often human
> - System state typically represents the progress of the business process.
> - The actor and system exhibit a kind of client-server relationship.

> Interactive systems are most common in web-based applications

### Event-Driven systems
> - receives from and controls external entities
> - Do not have to respond to every incoming event  
> - external entities are often hardware devices as opposed to human beings.

> Often seen in embedded systems.

### Transformational systems
> - A network of information-processing activities. (Transforms input into output)
> - Little or no interaction when transforming input into output.
> - Usually stateless
> - Require computationally expensive output.

> Commonly seen in scientific or mathematic computation but could also occur in business applications.

### Database subsystems
> - Hides a database from the rest of the system.
> - is only responsible for storing and retrieving of objects from the database.



## Docks System
Docks can be seen as an interactive system as it waits and responds to requests sent in by an
actor. The actor is human unlike in Event driven systems and the request must be
processed or the actor must be notified if it cannot be processed. A certain client-server relationship is also present. All interactions start and end with the user so it has to be interactive.    
