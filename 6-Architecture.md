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


##System Types 
> The type of system significantly influences the modeling analysis, design, implementation, 
and  testing of a system. The following are four types of commonly seen systems. 
- Interactive subsystems
- Event-driven subsystems 
- Transformational subsystem 
- Database subsystem

### Interactive 
>       


