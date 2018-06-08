Software Quality Assurance is part of the development lifecycle for
the project. TODO: Introduction

## 19.2 Software Quality Attributes
> A _software attribute_ describes, or characterises, one aspect of
> interest in the software.
>
> For example: Memory consumption, complexity

> A _software quality attribute_ is a software attribute that describes
> or characterises, a quality-related aspect of the software

#### Reliability
> **Reliability**: The capability of the software product to maintain a specified
> level of performance when used under specified conditions.

Interpreted as "The software should perform the required functions
under stated conditions to produce correct and consistent results".

Docks places high priority on reliability. Since Docks interfaces with Docker
and has the power to manage critical bussiness infrastructure, functions
performed by Docks need to be correct. It should perform as the user
expects.

#### Robustness
> In computer science, robustness is the ability of a computer system to cope
> with errors during execution and cope with erroneous input.

All code written should be robust and handle all potential errors.
However since the core functionality revolves around Docker, Docks relies
on Docker to handle erroneous input and return error messages.

Specific examples would be to handle responses from the Docks API.
The response could indicate an error with the requested operation,
or that the user is not authenticated.

#### Efficiency
> **Efficiency**: A set of attributes that bear on the relationship between
> the level of performance of the software and the amount of resources used,
> under stated conditions.

Areas of focus with regards to efficiency:
- Only the required (minimal) API calls should be made to display information
- Only the required (minimal) data should be sent to the client to perform
  required functions

#### Interopability
> The capability of the software product to interact with one or more
> specified systems.

Docks has a high degree of interopability:
1. Docks API exposes an interface accessible using HTTP, therefore allowing
  communication over the network
2. The Docks API is defined using [API Blueprint](https://apiblueprint.org/) - "A powerful high-level API description language for web APIs."
3. The Docks API returns data in JSON, a standardised format according to [ECMA-404](https://www.json.org/)

#### Maintainability
> The  capability  of  the  software  product  to  be  modified.
> Modifications  may  include  corrections, improvements  or  adaptation
> of  the  software  to  changes  in  environment,  and  in  requirements  and
> functional specifications ([^iso9126-1])


### References
[^iso9126-1]: https://www.iso.org/standard/22749.html
