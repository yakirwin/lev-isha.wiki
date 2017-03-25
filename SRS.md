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


## Introduction

### Goal

The developed application will allow women to better know how to take care of their health.
The user will provide some personal information such as as age, weight and height - using this information the application will suggest which exercise should be taken, which physical examinations to ask for, what food is good for them and some other general health tips.

### Renovation Team Management

* Team chat room - per renovation team
    * Pin important information
    * Allow private messages ("Whisper")
* Team members' RSVP status
* Task list management and task assignment
* Required tools list
* Project schedule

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
 * System access requires devices capable of running web applications (e.g. smartphones, laptops etc)
 * Supports only android OS
 * Can't send personal information over the internet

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
* Requirements Table **(optional)**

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
| Scenario Name                    | Setting up reminders |
| Main Actor                       | Patient  | 
| Goal                             | Set up reminders regarding future checkups  | 
| Scope                            | Current Session, Calendar | 
| Description                      | A patient will be able to set up reminders regarding future checkups for better time management and preventing the possibility of forgetting| 
| Trigger                          | Setting up reminder | 
| Prerequisites                    | None  | 
| Successful completion conditions | Reminder successfully created  | 
| Failure end conditions           |  Reminder failed to be created | 
| Scenario major success           | <ol><li>Guest presses "Set Reminder" button</li><li>Fills all of the required parameters</li><li>Confirms reminder</li><li>Reminder created successfully</li></ol>  | 
| Extensions ( errors )            | Connection problem with calendar app  | 

<hr/>


### Use-Case 2 

|  Subject  |   Description        |      
|-----------|----------------------|
| Scenario Name                    | Create Renovation Project |
| Main Actor                       | Admin | 
| Goal                             | Create project page with the project information and the assigned Team Manager | 
| Scope                            | System, Admin User, Team Manager User | 
| Description                      | Admin will fill out a Project Creation Form and Sumbit it to create a new Project in the system   | 
| Trigger                          | Filling and Submitting a Project Creation Form  | 
| Prerequisites                    | Must be logged in as an Admin User  | 
| Successful completion conditions | Project was created and added to System  | 
| Failure end conditions           | Missing required form parameters, Form failed to send  | 
| Scenario major success           | <ol><li>Admin presses "Create New Project" button</li><li>Fills form with all the required parameters <ul><li>Address</li><li>Referrer</li><li>Required tools</li><li>Project duration estimation</li></ul></li><li>Submits Form</li><li>Form sent successfully</li><li>Loads Project Info page for review</li></ul>  | 
| Extensions ( errors )            | Connection problem while submitting form  | 

## User Stories 

|   | User Story | Short Description |
|---|--------------------|-----------|
| 1 | Patient Usage    | As a Patient, i wish to use the application and view information that is relevant to me |
| 2 | Admin | As Admin, i would like to change and update information on our server, as dictated by our doctors |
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

## Requirements Table (optional)

#### View a [Live Prototype](http://www.lev-isha.org/)

![survey](https://i.imgur.com/vIxQDDM.png)

<hr/>

![after_survey](https://i.imgur.com/Aqq7lx9.png)