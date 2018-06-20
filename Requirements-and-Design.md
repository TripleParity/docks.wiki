The purpose of this document is to explore the requirements of the project and provide potential solutions.

## The Problem
- SSH access to a manager node is not always possible or convenient
- While Docker CLI is extremely powerful, it requires experience and knowledge to use effectively
- Docker CLI requires multiple commands to perform simple tasks

## The Solution
- Expose the essential management functions using a web interface

## Docks API
- Adds layer of authentication and authorization to the Docker API
- User management
- Stack and service config management
- Expose functionality that requires multiple requests to Docker API

## Docks UI
- Provides an interface for Docks API

## Docker Requirements
### Create
- [ ] [Deploy stack](#deploy-stack)
- [ ] Deploy service
- [ ] Create network
- [ ] Create volume

### Update
- [ ] Update stack
- [ ] Update service

### Remove
- [ ] Remove stack
- [ ] Remove service
- [ ] Remove network
- [ ] Remove volume

### View
- [ ] View stacks in swarm
    - Stack name
    - Number of services
- [ ] View services in swarm
    - Service name
    - Associated stack
    - Replicas
    - Image
- [ ] View tasks in a service
- [ ] View tasks in the swarm
    - Perhaps only view the latest version of the task?
- [ ] View networks
    - Name
    - Driver
    - Scope
- [ ] View volumes
    - Name
    - Driver
- [ ] View logs for service
- [ ] View logs for task
- [ ] View nodes in the swarm
    - Hostname
    - Status
    - Availability
    - Manager Status
    - Engine version

## Security Requirements
- [ ] Only authenticated users may communicate with Docks API
- [ ] Users may only perform operations for which they are authorized
- [ ] Audit log
- [ ] Two Factor Authentication
- [ ] Ability to use fail2ban to prevent brute force attacks

## Team Requirements
- [ ] Team based roles
    - Team Leader
        - Create and add users into managed team
    - Super User
        - Deploy and remove
        - Bind mounts
    - Normal User
        - Deploy and remove
    - Guest
        - No access to sensitive information
        - Cannot deploy or remove
        - Should only be able to view
- [ ] Global roles
    - Admin
        - No restrictions - can modify any resource
        - Treat as `root`
        - Change potential Docks settings
- [ ] Admin can create and manage teams
- [ ] Team leader can add users to team

## User Management Requirements
- [ ] Create new users given `username/password`
- [ ] User can change own password
- [ ] Admin can change other's password
- [ ] Delete user

## Design
### Configuring Stacks and Services
One way is to provide a form for setting up and modifying stacks and services, however given the amount of options this would be unreasonable.

A better solution would be to use a compose file for stacks and services.
This gives the user full flexibility to deploy whatever they want and also to use existing compose files. Stand alone services created using a compose file can be tagged by Docks to exclude being listed in the stacks view. 

### Updating services outside of Docks
- Storing the compose file in the database and then having the stack/service manually rolled back. Perhaps associate the config with the service version
    - The service contains a `PreviousSpec` section in the inspection.
    - When a config is modified using the Docks interface, and updated at field is stored with the file. This can then be compared with the service's updated at. If the services was updated outside of Docks we can notify the user that the config on Docks might not be the latest - they should consult the system administrator.

### Using existing networks in compose file
Some services may require attaching to an existing network that is created outside of docker-compose

We need to provide an interface for creating networks.
Perhaps auto generate a form from JSON schema?

### Deploy Stack