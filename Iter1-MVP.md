# Iteration 1 - Minimum Viable Product

## Iteration Goals
In this iteration we will focus majorly on 2 things, the abstract classes, interfaces and APIs
of our application, and the base features graphical user interface (GUI).

## Team Roles
Our team is dynamic and issues are assigned on "as needed"-basis.

## Relevant links
- [issues](https://github.com/yakirwin/lev-isha/issues?utf8=%E2%9C%93&q=milestone%3A%22Iteration%201%20-%20MVP%22%20)
- [main board](https://github.com/yakirwin/lev-isha/projects/1)
- [source code of current app](https://github.com/yakirwin/lev-isha/tree/master/lev-isha)

## Task Management
#### Total Estimation
We estimate the work length to be at 3 weeks.

#### Abstract classes and APIs:
- Personal Profile - this class will represent the users personal profile, with
simple setters and getters, the information will be saved on the local internal memory,
plus the ability to add on the fly any additional information that the user might
be interested in saving. #8 
- Todo-List - this class will represent a check-list for the user to use
before (and after) visiting her doctor. the list will have the outline items that
will be defined by our organization, with the ability to add and subtract items
with ease. #12 
- Personal Health Recommendations - this class should implement a lightweight
API to retrieve information from the applications local DB as fast as possible based
on the users information. this API will of course be implemented using android conventional loaders.
- Calender connection - this class will be very simple, providing simple connection
to the androids native calender app, with the ability to present status messages regarding
successes and fails. #11 

#### Components Graphical User Interfaces (GUIs):
- Personal Profile - The GUI of the personal profile will be a simple form-styled
GUI with big text and readable font. tapping on any field should give the ability
to modify its value. #10 
- Calender - the calender connection will have no GUI, it will be fully utilized by
the native calender app.
- Todo-List - the GUI of the list will be implemented using styled scrollable layout,
again, with big and readable font, tapping on any field should give the ability
to modify its value. #13 
- Personal Health Recommendations - this GUI will be the most complex of the bunch,
it will include these 6 components in any way seems feasible (its hard to predict in which
way those components will look the best, some trial and error are in place):
    - General Health
    - Identification of Risk Factor
    - Recommended Vaccines
    - Cancer Survey Test
    - Nutrition Recommendation
    - Physical Exercise

#### Main Menu
The main menu will be composed of big and readable text and buttons.
the application will be in hebrew, as instructed by our organization.
The main menu will include the following options:
- Personal Profile Section
- Personal Health Recommendations based on your profile
- "Todo-list" to check your readiness to an upcoming examination
- Setting up reminders in the native android calendar application

#### Additional requirements:
- When the user first boot up the application the app should advice the user
to set up her personal profile.

***

## Meetings Summaries
We consulted with the client and showed them the current product. We explained them how to install the app and what we have done. Their response as been summarized (it is a mixture of phone calls, meetings and mails) here (translated from Hebrew):

"Thank you all very much! looks great, exciting to see!
I am attaching the current up to date logo for you to change.
A few ideas:
Could you insert Hanny Nahmias picture in the main app page?
could you change the background? maybe something more blue or Bordeaux?
In the data insertion - it is written to insert height in centimeters but our system accepts meters (it just don't calculate BMI), could you add error for wrong data input range?
As for family background, when inserting data in the website it shows extra info explaining what is the meaning of it - is there a possibility to add it?
Why have you added the name? Is it applicable anywhere?
In the checklist - could you make the window for doctor visit date insert the date straight away?
Again, Thank you very much for all the work!!!".

Throughout the exchange we have added the new requirements and implemented new solutions as appropriate, for more checkout the [issues](https://github.com/yakirwin/lev-isha/wiki/Iter1-MVP#relevant-links) link.

## Retrospective

### Process, Methods & Tools
We used Android Studio as our main developing environment. Each of us written his code on his own local machine while we performed the actual merging, building and compiling on a single machine (Android Studio is a resource hog program).

### Client Feedback
After we received our clients response regarding the apps initial version we implemented the more trivial tasks such
as color changes and text while other changes regarding additional functionality we added to our iteration 2, while emphasis the fact that some of there feature are not guaranteed to be ready in time, and such will be marked as optional.

## Next [Iter2-AOFF](https://github.com/yakirwin/lev-isha/wiki/Iter2-AOFF) Planning