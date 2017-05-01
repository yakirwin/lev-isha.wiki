# Iteration 1 - Minimum Viable Product

In this iteration we will focus majorly on 2 things, the abstract classes, interfaces and APIs
of our application, and the base features graphical user interface (GUI).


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
