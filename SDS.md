# SDS - Software Design Specification

## Introduction Document Goals
This document will outline in detail the software architecture and design for the Project 'Lev isha' android application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.

### Main Product Features & Capabilities
* **User friendly** - The app would be easy to use and intuitive, even for the elderly.
* **Similar GUI**  - Design resembling the one already implemented in their website.
* **Flexible code** - The Code is organised such is that it's easy to manipulate it later and it's simple enough to add features as needed.
* **Automatic updates** - Built in the system settings.
* **Medical information** - Medical data entered by the user would be secured and will stay inside the app.


## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SRS]]
- [[SDS Review Summary]]

## UML Modeling

### Behaviour : Sequence and/or State Diagrams

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex1.png?raw=true"/></p>

### Description
As can be seen, all connections to the server are stateless (resembles HTTP server-client communication) as it greatly increase system responsiveness.

***

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex2.png?raw=true"/></p>

### Description
Same with the first sequence diagram, all connections are stateless.

***

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex3.png?raw=true"/></p>

### Description
All android services are generalized through intents to decrease dependencies of specific apps and features.

***

<p align="center">
<img align="center" src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/sequence_ex4.png?raw=true"/></p>

### Description
The application will access the phones memory only when absolutely needed, as it's a "resource hog".

***

### Persistence
System data is stored in one specially generated file inside a local folder in the app. 
Also, options file in the app would be maintained and changed as needed.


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