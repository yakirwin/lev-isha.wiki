# Iteration 2 - Additional Offline Features

## Table of Contents
- [Iteration Goals](#iteration-goals)
- [Team Roles](#team-roles)
- [Task Management](#task-management)
  * [Programming requirements](#programming-requirements)
    * [Abstract classes and APIs](#abstract-classes-and-apis)
    * [Components Graphical User Interfaces (GUIs)](#components-graphical-user-interfaces-guis)
    * [Additional requirements](#additional-requirements)
  * [Relevant links](#relevant-links)
  * [Total Estimation](#total-estimation)
  * [Project board screenshots](#project-board-screenshots)
- [Documentation](#documentation)
- [Meetings Summaries](#meetings-summaries)
- [Retrospective](#retrospective)
  * [What worked and worked less with this iteration](#what-worked-and-worked-less-with-this-iteration)
  * [Project progress](#project-progress)
- [Screenshot from the end of the iteration](#screenshot-from-the-end-of-the-iteration)
  * [Main Manu](#main-manu)
  * [Personal Profile](#personal-profile)
  * [Records Screen](#records-screen)
  * [The "Preparation To The Doctor" Screen](#the-preparation-to-the-doctor-screen)
  * [The "At The Doctor" Screen](#the-at-the-doctor-screen)
  * [Blood Test Result Screen](#blood-test-result-screen)
- [Process, Methods & Tools](#process-methods--tools)
- [Client Feedback](#client-feedback)


## Iteration Goals
- Resign the checklist activity.
- Add the ability to record the sessions with the doctor.
- Add a screen that will collect, display and organize said records.
- Add the ability to share records.
- Add the ability to save doctor checkups to the native calendar.
- Add notifications to the app.

## Team Roles
Our team is dynamic and issues are assigned on "as needed"-basis.

## Task Management

### Programming requirements:
#### Abstract classes and APIs:
- Create notification center in which the app would be able to inform the user
of various events such as doctor inspections, reminders, etc.
this API will not have any hand-written gui as (obviously) the only graphical hints
that the user will have is the notification itself which ties to the android OS.
- Create class that would be able to use the phones microphone in order to record
the doctors meeting.

#### Components Graphical User Interfaces (GUIs):
- Create a screen that would show all of the recordings that the user had taken
with the ability to sent the recordings via E-Mail.
- Create a new screen that would show explanation regarding blood test results with
links to appropriate resources.

#### Additional requirements:
- Create graphical clues ( implement as arrows) which hints the any long page can be rolled down.
- Finishing to translate the application.
- Change apps color scheme.
- Add boundary to the personal profile fields.
- Remove the ability to add and delete personal profile entries, while also removing the last name field.

### Relevant links
- [issues](https://github.com/yakirwin/lev-isha/issues?utf8=%E2%9C%93&q=milestone%3A%22Iteration%201%20-%20MVP%22%20)
- [main board](https://github.com/yakirwin/lev-isha/projects/1)
- [source code of current app](https://github.com/yakirwin/lev-isha/tree/master/lev-isha)

#### Total Estimation
We estimate the work length to be at 3 weeks.

#### Project board screenshots
Project Management Board - Iteration 2 - start:
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/StartOfIter2.png?raw=true" width="700" height="280" /></p>

Project Management Board - Iteration 2 - conclusion:
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/EndOfIter2.png?raw=true" width="700" height="280" /></p>

## Documentation
- [Sequence Diagrams](https://github.com/yakirwin/lev-isha/wiki/SDS#uml-modeling)
- [User Manual](https://github.com/yakirwin/lev-isha/wiki/User-Manual)
- [Non-Functional Requirements](https://github.com/yakirwin/lev-isha/wiki/SDS#non-functional-requirements)

## Meetings Summaries
We kept constant connection with the client all throughout this iteration, mainly by mail and phone. See [client feedback](https://github.com/yakirwin/lev-isha/wiki/Iter2-AOFF#client-feedback) for further information.

## Retrospective
We re-designed the app according to the client review.
overall changes to existing assets includes:
- Redesign of the main menu
- Redesign of the personal profile screen
- Redesign of the content of the personal profile
- Redesign of the personal health recommandations screen
- Redesign of the checklist activity

Besides changing and editing existing content we added exiting additional features, such as recording capabilities, with the ability to listen, share, delete and maintain all of your records with an in-app convenient interface.
A blood test result guide that will help the user read its important values from every blood test taken, with extensive additional information for those who interested in reading further.
Furthermore the app will now notify on upcoming doctor examination without any dependence of the actual phones calendar.
the app has its own time keeping mechanism to keep tracks of important events, such as doctor examinations, birthdays and periodic checkups.
An overhaul enhancement of the application has been taken place in the form of making the app more efficient and user friendly with big fonts and nice and alluring animations. additionally we added translations, fixed bugs and tested the app on variety of android devices. We also updated the app to support android O (android 8) as a way of future proofing the app, while making sure the app can't be displayed in landscape mode to prevent distorted display.

#### What worked and worked less with this iteration:
We didn't anticipated the amount of work it would require to implement the time-keeping mechanism, as it was hard to both write and test (checking that the notifications pops on time and when then should to).
also the client had additional input on the apps design, as the feedback implied, they wanted to edit further the screen of the app.
There facts will force us to postpone any additional new features, until every request is answered.
Besides that, the animations turned out really good, it was a major boost to the overall appearance of the application,
also the redesign of the checklist activity turned our to be really alluring and the client love it!

#### Project progress:
The project is in quite a good place, we implemented every feature that was initially asked by the client, so now we can focus on adding additional feature, while of course fixing any new problem that may rise.
We do however need to stick to the timeline and not get carried away with objectives that are unobtainable in the remaining time frame.
It is important to keep track of running objectives to see where we stand at all time.

### Screenshot from the end of the iteration
#### Main Menu
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/1.png?raw=true" width="290" height="510" /></p>

#### Personal Profile
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/2.png?raw=true" width="290" height="510" /></p>

#### Records Screen
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/3.png?raw=true" width="290" height="510" /></p>

#### The "Preparation To The Doctor" Screen
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/4.png?raw=true" width="290" height="510" /></p>

#### The "At The Doctor" Screen
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/5.png?raw=true" width="290" height="510" /></p>

#### Blood Test Result Screen
<p align="left">
<img src="https://github.com/yakirwin/lev-isha/blob/master/raw_materials/6.png?raw=true" width="290" height="510" /></p>

### Process, Methods & Tools
We used Android Studio as our main developing environment. Each of us writes his code on his own local machine while we performed the actual merging, building and compiling on a single machine (Android Studio is a resource hog program).

### Client Feedback
"Thanks very much!! looks great!

there are a few things that could be fixed:

1. In the profile: instead of private name - name. Instead of weight, write: weight in KG. Instead of height: height in CM. In the error message of the height, instead of writing the appropriate range you should write: 'please enter your height in CM, for example 165'. Could you show in the profile view a view that would emphasize the need to fill the field?

2. Why next to the categories there is the digit '0'? Could you show a different icon?

3. In choosing the age - the year choosing is not intuitive. Is there a different way?

4. Smoking - the question in the window should be: 'do you smoke?'

5. There is the need for some kind of a button in the personal profile that instructs about ending/saving, or going back. In general there should be some kind of a button in all of the pages, if possible.

6. Doctor appointment - is it possible for the event name that is saved in the diary to be the doctor name?

7. Is it possible to add an option to save the 'before doctors appointment' page and work on a new page? What happens  if I want to schedule two doctors appointments or more? same for the 'after the doctors appointments' - the pages should stay so it would be possible to search them later.

8. The application doesn't allow me to record, when I press the record a pop up message says 'No microphone found'.

9. Blood test results - the page text isn't in the right order. The first line should be the explanation on the entry + recommended entry. Line underneath should be "what is cholesterol..." and so on and so forth, with the link next to it. You can try to bold the first line and the second will be with just inclined font.  Mg and alike should be with apostrophe (note: relevant only in Hebrew of course).

10. In the birthday reminder there should be a space between congratulations and the name. In addition - the message pops up in my phone so that I see only part of the text. When I click the message it takes me straight to the app and the message disappears, so that I never see the full message.

11. Is it possible for the desktop icon to look differently? And for it to be called "Lebriutech" (for you health)?.

12. Is it possible for Hanny to also appear in the main page (we asked in the past, is it possible?)?

13. Do we need an app description for the app store (play store)? 

We can talk about those thinks on the phone if something isn't clear.

Thanks again!!!"

## Next [Itere-AONF](https://github.com/yakirwin/lev-isha/wiki/Iter3-AONF) Planning