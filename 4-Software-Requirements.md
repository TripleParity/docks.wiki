## 4.1 Software Requirements
> Are capabilities the system must deliver

### Software Constraints
> Are restrictions on the solution space of a software

#### Docks constraints
- The user interface is programmed using angular, Type Script, HTML 5 and Bootstrap
- The application must be viewed through a browser that runs JavaScript.
- The system must adhere to the interface of Docker as our system is limited to running only what Docker can run
- We can only use open source libraries
- All resources cannot depend on external resources and need to run locally or without internet access.

## 4.4 types of Requirements
> - **Functional Requirements**:  
> Statements of information processing capabilities that the system must posses.
> - **Non Functional Requirements**:
> Divided  into several categories:
>   - Performance Requirements
>   - Quality Requirements
>   - Safety Requirements
>   - Security Requirements
>   - interface Requirements    


> **Performance Requirements**
> specify the effectiveness and efficiency of the system.

#### Docks Performance Requirements:
- The system must be able to handle incredibly large object sizes ie. hundreds/thousands of tasks.
- The system must at least load an interface within 5000 milliseconds (5 seconds).
- The system must achieve a score of above 60 using the lighthouse testing tool.
- The system must respond to requests within 1000 milliseconds.


>**Quality Requirements**:
> Desired software attributes including reliability, availability...

#### Docks Quality Requirements:
- The system must be reliable.
- The system must be user friendly.
- The system must be secure.
- The system must be accurate.

>**Safety Requirements**:
> capabilities in preventing the system from entering an unwanted state.

#### Docks Safety Requirements:
- Must validating user input to prevent causing a system crash when the API is expecting a certain data type.
- Must send updates or notify the user if a container has crashed or is behaving unexpectedly.
- Must keep a log of all processes performed by users.

> **Security Requirements**:
> The capabilities of protecting the system resources such as data and programs from malicious attack.

#### Docks Security Requirements:
- Must ensure user Authentication.
- Must limit users functionality by only allowing them access to certain functionality ie. read only.
- Must use hashing methods to encrypt the data stored in the database.
- Must validate user input to ensure no malicious data was inputted.     

> **Interface Requirements**:
> Specify the look and feel, interfacing and interaction behavior.

#### Docks Interface Requirements:
- Must be intuitive and easy to use. Provide quick access to what the user is looking for/needs.
- Must allow the user to customize their view to best suit their needs.
- Must limit the number of containers/objects displayed per page to 20.
- The interface must communicate with the Docks API when the user interacts or makes a request with the system.     
