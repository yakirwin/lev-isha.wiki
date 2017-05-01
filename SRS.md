# SRS - Software Requirements Specification
 
## Project Information
* Name: Project 'lev-isha'
* Team
  * Yakir Winograd
  * Jonathan Maimon
  * Elchai Bentov
  * Avihu Harush
  * Tzlil Alfasi


### Related Documents
* [Project Inception](../wiki/Inception)

### Prototype & Risk Status 
[Prototype](https://github.com/yakirwin/lev-isha/tree/master/lev-isha)

## Risks
| # | Risk's type | Risk | Severity (1-3) | Probability (1-3) | Weight | Response / Prevention program |
|---|-------------|------|----------|-------------|--------|-------------------------------|
| 1 | Technology | New Technology | 2 | 1 | 2 | Take an online Mean course<br/> Build Prototype |
| 2 | Resources | Machines Breaking | 3 | 2 | 6 | Back up all data & progress [here](https://github.com/yakirwin/lev-isha) |
| 3 | Estimation | Time Shortage | 3 | 2 | 6 | Expectations management with the client along the way, maintainance of realistic goals |
| 4 | Development | Lack of coordination between group members | 3 | 2 | 6 | Medium | Clear distribution Of work between group members while keeping a healthy communication between us, weekly check of status |
| 5 | Estimation | Client lack of confidence in his desires and needs | 2 | 1 | 2 | We'll start with very clear work plan and write a program as modular as possible to enable future changes easily. Also, we'll create a prototype to present to the client as soon as possible |
| 6 | Development | Lack of back-end support | 3 | 1 | 3 | Expectations management with the client, making sure they understand what needs to be done to keep the application running well after the end of development |
| 7 | Estimation | Needs changed | 3 | 2 | 6 | Expectations management with the client, building a modular app so feasible changes could occur |

<hr/>

## Table of Contents
  * [Introduction](#introduction)
    * [Goal](#goal)
    * [Scope](#scope)
    * [Glossary](#glossary)
    * [Overview](#overview)
  * [Use Cases](#use-cases)
    * [Actor & Stakeholder Table](#actor-and-stakeholder-table)
    * [Main Use-case diagrams](#main-use-case-diagrams)
    * [Use-case 1](#use-case-1)
    * [Use-case 2](#use-case-2)
  * [User Stories](#user-stories)
  * [Other / Non-functional Requirements](#other--non-functioanl-requirements)
    * [Hardware Requirements](#hardware-requirements)
    * [Software Requirements](#software-requirements) 
    * [Additional Requirements](#additional-requirements)
  * [User Interface Prototype](#user-interface-prototype)
  * [Client review](#client-review)


## Introduction

After a brief research "Hadassah-Ein-Kerem" hospital women department concluded that one of the main problems that effect the women that attend their clinic is medical awareness and ambiguity, and thus they decided that its due time to create a website where women could insert their personal data and details about their habits to get somewhat appropriate recommendations regarding health and periodic checkups. Those results, however, were not tailor made for each and every individual that used their site, and so they reached us in an attempt to compose an android app that will be more up-front and personal, with a more coherent user-experience and results that are tailored for each user.

### Goal

The developed application will allow women to better know how to take care of their health.
The user will provide some personal information such as as age, weight and height - using this information the application will suggest which exercise should be taken, which physical examinations to ask for, what food is good for them and some other general health tips.

<hr/>

## Scope

The application will be designed in Server-Client model

### Back-End
* Data persistence using a Database
* User permissions (Admin, Guest)

### Front-End

* User provide private information
* Tips regarding: health care, diet, fitness etc
* Physician form
 
### System Limitations    
 * Supports only android OS
 * Can't save personal information due to patient confidentiality

### Performance and Reliability
 * The application would be light
 * The application will be optimized for mobile devices only (android app)
 * The application would be consistent with the given information
<hr/>

## Glossary


|    |  Term  |  Description | 
|----|----------------|-------|
| 1 | Patient | A user who can connect to the application with the goal of receiving information | 
| 2 | Doctor  | A user who is authorized of editing the server-side stored information regarding health |
| 3 | Admin |  A user who in practice can edit the server stored information | 

<hr/>

## Overview

The rest of the document contains:
* Use-Case diagrams
* User Stories
* Other / Non-functioanl Requirements
* User Interface Prototype


## Use Cases
 
### Actor and Stakeholder Table

|   | Actor          | Interests | 
|---|----------------|-----------|
| 1 | Patient      | Systems primary user, can view health tips and edit personal info | 
| 2 | Doctor   | Managing health information and tips | 
| 3 | Admin          | The actual person to edit the database |  
| 4 | Database          | Holds all information regarding health tips and information, NOT including personal info |

<hr/>


### Main Use-case Diagrams 

![UseCase](https://github.com/yakirwin/lev-isha/blob/master/raw_materials/use_case1.png?raw=true)

<hr/>


### Use-Case 1 

|Subject|Description|      
|-------|-----------|
| Scenario Name                    | Setting Up Reminders |
| Main Actor                       | Patient  | 
| Goal                             | Set up reminders regarding future checkups  | 
| Scope                            | Current Session, Calendar | 
| Description                      | A patient will be able to set up reminders regarding future checkups for better time management and preventing the possibility of forgetting| 
| Trigger                          | Setting up reminder | 
| Prerequisites                    | None  | 
| Successful completion conditions | Reminder successfully created  | 
| Failure end conditions           |  Reminder failed to be created | 
| Scenario major success           | <ol><li>User presses "Set Reminder" button</li><li>Fills all of the required parameters</li><li>Confirms reminder</li><li>Reminder created successfully</li></ol>  | 
| Extensions ( errors )            | Connection problem with calendar app  | 

<hr/>


### Use-Case 2 

|  Subject  |   Description        |      
|-----------|----------------------|
| Scenario Name                    | Querying General Health Tips |
| Main Actor                       | Patient |
| Goal                             | Query general information from the server |
| Scope                            | Database | 
| Description                      | The patient will query information from the database, to get general health tips   | 
| Trigger                          | Querying Information | 
| Prerequisites                    | None  | 
| Successful completion conditions | Information was successfully retrieved from the server | 
| Failure end conditions           | Information was not successfully retrieved from the server  | 
| Scenario major success           | <ol><li>User presses "General Tips" button</li><li>Wait for server to connect <ul><li>Address</li><li>Referrer</li><li>Required tools</li><li>Project duration estimation</li></ul></li><li>Submits Form</li><li>Server connected successfully</li><li>Loads information to the screen</li></ul>  | 
| Extensions ( errors )            | Connection problem while querying information from the server|

## User Stories 

|   | User Story | Short Description |
|---|--------------------|-----------|
| 1 | Patient Usage    | As a Patient, I wish to use the application and view information that is relevant to me |
| 2 | Admin | As an Admin, I would like to change and update information on our server, as dictated by our doctors |
| 3 | Security           | All the personal information will not be sent over the internet, and will be saved locally |

<hr/>

## Other / Non-functioanl Requirements
* Lightweight
* Ease of use
* Secure

### Environmental / Software Requirements
* Android Studio

### Hardware Requirements
* Server
* Device with Web Accessibility

### Additional Requirements
* User friendly interface
* Easy to use for non-technical audience
* Protect sensitive user information (does not store user data on the cloud)

## User Interface Prototype
*Under Construction


#### View a [Live Prototype](http://www.lev-isha.org/health_recommendations_app/)

![survey](https://i.imgur.com/vIxQDDM.png)

<hr/>

![after_survey](https://i.imgur.com/Aqq7lx9.png)

### Client review
"We have some problems with the server and its maintenance team. I want to move to app-updates based changes and get rid of the server side such that all data is stored locally on the app.
In general all looks good, great job."