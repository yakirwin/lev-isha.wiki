# SDS - Software Design Specification

## Introduction Document Goals
This document will outline in detail the software architecture and design for the Project 'Lev isha' android application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.
### Main Product Features & Capabilities

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Behaviour : Sequence and/or State Diagrams

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex1.png?raw=true"/></p>

### Description
As can be seen, all connections to the server are stateless (resembles HTTP server-client communication) as it greatly increase system responsiveness.

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex2.png?raw=true"/></p>

### Description
Same with the first sequence diagram, all connections are stateless.

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex3.png?raw=true"/></p>

### Description
All android services are generalized through intents to decrease dependencies of specific apps and features.

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex4.png?raw=true"/></p>

### Description
The application will access the phones memory only when absolutely needed, as it's a "resource hog".

### Persistence

### Non-functional Requirements
* Accessibility
* Documentation
* Efficiency
* Fault tolerance
* Maintainability
* Modifiability
* Privacy
* Performance
* Portability
* Response time
* Security

### Wireframes