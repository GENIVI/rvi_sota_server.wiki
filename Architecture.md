# SOTA Architecture

The SOTA System includes a client and server, communicating using the RVI protocol. The SOTA Server is comprised of three sub-modules:

 - [core](https://github.com/advancedtelematic/sota-server/tree/master/core) - The central component of the SOTA server that implements package queuing and distribution
 - [external-resolver](https://github.com/advancedtelematic/sota-server/tree/master/external-resolver) - An implementation of a package resolution server, which maps VINs to a list of software components to be installed on a vehicle
 - [web-server](https://github.com/advancedtelematic/sota-server/tree/master/web-server) - The web interface to the SOTA server, allowing administration of vehicles and software components
 - [sota_client](https://github.com/advancedtelematic/sota_client) - The vehicle-resident SOTA download client

The system architecture is illustrated here:

![System Architecture Diagram](https://github.com/advancedtelematic/sota-server/raw/master/docs/architecture/System-Architecture-Diagram.svg)

The data model for the system is illustrated here:

![Data Model Diagram](https://github.com/advancedtelematic/sota-server/raw/master/docs/architecture/Data-Model.svg)
