<!-- TOC depthFrom:1 depthTo:3 withLinks:1 updateOnSave:1 orderedList:0 -->

	- [19.2 Software Quality Attributes](#192-software-quality-attributes)
	- [19.3 Quality Measurements and Metrics](#193-quality-measurements-and-metrics)
		- [19.3.1 Usefulness of Quality Measurements and Metrics](#1931-usefulness-of-quality-measurements-and-metrics)
		- [19.3.2 Conventional Quality Metrics](#1932-conventional-quality-metrics)
		- [19.3.4 Object-Orientated Quality Metrics](#1934-object-orientated-quality-metrics)
	- [19.4 Software Verification and Validation](#194-software-verification-and-validation)
		- [19.4.1 Inspection](#1941-inspection)
		- [19.4.2 Walkthrough](#1942-walkthrough)
		- [19.4.3 Peer Review](#1943-peer-review)
	- [19.5 Verifiation and Validation in the Life Cycle](#195-verifiation-and-validation-in-the-life-cycle)

<!-- /TOC -->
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

Coding standards defined by the Nodejs community are used in the project, therefore
the anyone from the community should already be familiar with the conventions
used in the project.

Functions should be well documented and reusable for future additions
or modifications.

#### Testability
> The capability of the software product to enable modified software to be validated ([^iso9126-1])

> The aptitude of the software to permit all desired and applicable forms of
> assessment, including inpections, peer review, white-box testing, and black-box
> testing. ([^kung])

Part of the Agile Development Methodoligy is Continuous Integration and Testing.
On each change to the source code, the automated testing process is trigged on
Travis CI. This requires code to be written such that is can be automatically
tested with minimal effort.

#### Portability
> The capability of the software product to be transferred from one
> environment to another. ([^iso9126-1])

Docker images are created for Docks, allowing Docks to run on any system where
Docker is supported. Docker provides the ability to run distributed applications
on different hardware and operating systems. Therefore when Docks is deployed
using Docker it has a high degree of portability

#### Reusability
> The aptitude of the software to permit itself to be used in a similar or
> different context with or without extension or customization ([^kung])

Docks has a specific purpose - to add a layer of authentication and autorisation
to the Docker API and expose the functionality using a web interface.

The GUI components such as the login page and layout can be reused, but the
purpose of Docks cannot be changed. On a high level Docks is not reusable.

#### Modularity
> The aptitude of the software to facilitate integration or arrangement
> of its component modules ([^kung])

Docks UI depends on more than 1,200 external modules (including dependency of a dependency).
These modules can be upgraded, downgraded or replaced with modules providing the same
interface. If one looks at modularity in this sense, then Docks is extremely modular.

When examining Docks itself, it is modular: modules in Docks API is separated
based on functionality. Docks UI also has separate modules for each GUI component.
This allows modules to be integrated and arranged differently.

#### Cohesion
> The degree of relevance of the functions of a software module with
> respect to the module's core functionality ([^kung])

Docks has a high degree of cohesion. Firstly on an architecture level
the UI is physically separate from the API. This is due to the functions
differing to the core functionality of the sub systems.

Modules in the API are separated based on function. E.G Authorisation in one
module and User Management in another module. Modules in the UI also follow
a layered approach to separate the functionality into appropriate modules.

#### Coupling
> The degree of dependency and interaction between a module and other modules ([^kung])

Due to the layed approach in the UI there is low coupling between modules.
A layer can be modified and only the above layer may need to change.

## 19.3 Quality Measurements and Metrics
> A _software measurement_ is an objecting and quantitative assessment of a software
> attribute ([^kung])

There may be different ways to measure an attribute, therefore it is neccesary
to standardise the measurements:

> A _software metric_ is a standard software measurement ([^kung])

Indicators can be derived from metrics.

> An _indicator_ is a measurement or metric value, believed to have
> a significant implication ([^kung])

### 19.3.1 Usefulness of Quality Measurements and Metrics

1. _Definition and use of indicators_. Measurements and metrics
    can be used to compute specific values. These values can then
    be used as indicators. For example if a function has more than 80 SLOC
    then it considered difficult to maintain and should be refactored.
2. _Directing valueable resources to critical areas_. Measurements, metrics and
    indicators are usefull for identifying the areas that require more resources.
    For example a complex module may require more time to test, or more time and
    skill to develop.
3. _Quantitative comparison of similar products_. If similar products differ greatly in
    size, then it may be worth investigating why.
4. _Quantitative assessment of improvement_. Having metrics allows us to measure
    the change caused by new code, or by following a certain methodology.
5. _Quantitative assessment of technology_. Does using Scite produce
    better quality code compared to InteliJ?
6. _Quantitative assessment of process improvement_. For example Capability Maturity
    Model Integration requires quantitative measurements to determine the level
    the organisation is operating at.

### 19.3.2 Conventional Quality Metrics
#### Requirements
- Requirements unambiquity
- Requirement Completeness
- Requirements Correctness
- Requirements Consistency

#### Design
- Fan In
- Fan Out
- Cohesion
- Coupling
- Modularity
- Module Design Complexity
- Design Complexity (tree)
- Integration Complexity (minimum number of test cases required to test integration)

#### Implmentation Metrics
- Lines of code
- Cyclomatic Complexity

#### System Metrics
- Reliability (MTBF = MTTF + MTTR)
- Availability (= MTBF/(MTBF + MTTR))

### 19.3.4 Object-Orientated Quality Metrics
- Weighted Methods per Class. Sum of complexity metrics of methods in class
- Depth of Inheritance Tree. The longest inheritance path from root to leaf
- Number of Children. The number of immediate children
- Coupling Between Object Classes. The number of classes it depends on
- Response for a Class. Number of methods in a class + number of methods called
    by the class
- Lack of Cohesion in Methods

## 19.4 Software Verification and Validation
- **Verification**: Are we building the product right?
- **Validation**: Are we building the right product?

### 19.4.1 Inspection
- Static analysis of code, artifacts, requirements specification ... test cases.
- Detects common error and anomalies such:
  - Unintialized values
  - Uncaught exceptions
  - Errors in arithmetic
  - Missing or inconsistent bussiness logic
- Detects everything your linter usually nags you about
- Technical staff review

### 19.4.2 Walkthrough
- Developer reads through the product while the team asks questions
- **Applicable** to expanded use case specifications, UI designs, program source code,
  dynamic pages
- **Effective** for gaining insight into complex functionality.
- **Participants:** Three to five technical staff members
- **Procedure**:
  1. Product overview presented
  2. Developer loudly reads through product and provides explanations.
      Team members ask questions and raise doubts. Developer answers
      questions and provides justifications. Action items are identified
      and recorded. Developer is given a deadline to fix issues.
  3. Developer fixes problems, produces a summary list and obtains approval
      from participants.

### 19.4.3 Peer Review
Product is review by peers, guided by a list of review questions, designed
to qualitatively asses aspects of the product. Assessment may vary between
peers due to technical background and expertise.

- **Applicable to**: Everything
- **Effectiveness**: Good for detecting problems that require human intelligence
- **Participants**: Three to fice reviewers with the required background or expertise

Procedure:
1. Product overview is presented to reviewers. Workable units are assigned to
    reviewers to review
2. Guided by review questions, reviewers evaluate the product independently
3. At review meeting, reviewers present their comments and suggestions.
    Developer answers questions and clarifies doubts. Improvements are discussed
    and the developer is given a deadline to implement the feedback.
4. The developer fixes issues and implements feedback. A summary of solutions
    are presented to the reviewers. Reviewers then accept or request additional
    changes
5. A second review meeting may be required, in which case the process is repeated

## 19.5 Verifiation and Validation in the Life Cycle
#### Requirements phase
- Requirements review, inspection, walkthrough and prototyping techniques are used.
- Requirements reviews:
  - Technical review
  - customer review
  - Expert review
- Technical review can be combined with inspection and peer review to check the requirements
    for the following:
  - _Completeness_: Important application and domain specific concepts should be
    defined, customer needs should be addressed, important bussiness cases,
    and bussiness rules should be complete.
  - _Consistency_: Concepts and rules should be defined consistently.
  - _Unambiquity_: Concepts and rules should be described clearly and accurately.
  - _Traceability_: Lower level requirements should correspond to higher level
    requirements, and use case tracability matrix reflects this.
  - _Feasibility_: The team should be able to deliver the system that satisfies
    the requirements within time and budget constraints
- Prototyping may be usefull to gather feedback from the customer.
- Prototypes can also assess the feasibility of the system

#### Design Phase
Read the textbook...

#### Implementation Phase
Read the textbook...

[^iso9126-1]: https://www.iso.org/standard/22749.html
[^kung]: #
