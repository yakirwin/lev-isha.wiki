# Project Inception / Planning Page

### Process
Out first step involves an initial planning and general drawing of the core functionality of our app and the systems at play while figuring out how they should work with each other. also, we had to set-up our git repository to be able to upload and share data easily with each other.
After that we'll begin to get our feet wet with some android-centric coding, while slowly writing the program's core functionality and connecting it to the hospitals server (no user interface as of yet).
The third part would be writing a simple user interface as fast as possible to present a functional app to our client (even if not fully realised as of yet), after that we will work closely with our contacts to produce a pleasing interface, based on real patients feedback if possible.
Finally we would add additional features, assuming our schedule would allow it.

### Initial Feature List

0. Pleasing and clear user interface
1. Setting up automatic calendar reminders (with the possibility of auto-renewal)
2. Local save of ther users info
3. Getting personal information regarding future checkups and health recommendations
4. General health related info for further enrichment

### Initial Planning

Iteration 0 => Initial planning and setting up our repository, wiki, and choosing our development tools
(Time Estimation: <1 Week)

Iteration 1 => Writing the program's core functionality and connecting the app to the hospitals server (Time Estimation: 4 Weeks)

Iteration 2 => Creating a basic user interface and presenting an alpha version to our client (Time Estimation: 2 Weeks)

Iteration 3 => Working with real life patient on the apps user interface, while getting feedback on the overall feel and usefulness of the various features and bug fixes (Time Estimation: 3 Weeks)

Iteration 4 => Adding additional features, given we had left enough time

### Risk Management

| # | Risk's type | Risk | Severity (1-3) | Probability (1-3) | Weight | Response / Prevention program |
|---|-------------|------|----------|-------------|--------|-------------------------------|
| 1 | Technology | New Technology | 2 | 1 | 2 | Take an online Mean course<br/> Build Prototype |
| 2 | Resources | Machines Breaking | 3 | 2 | 6 | Back up all data & progress [here](https://github.com/yakirwin/lev-isha) |
| 3 | Estimation | Time Shortage | 3 | 2 | 6 | Expectations management with the client along the way, maintainance of realistic goals |
| 4 | Development | Lack of coordination between group members | 3 | 2 | 6 | Medium | Clear distribution Of work between group members while keeping a healthy communication between us, weekly check of status |
| 5 | Estimation | Client lack of confidence in his desires and needs | 2 | 1 | 2 | We'll start with very clear work plan and write a program as modular as possible to enable future changes easily. Also, we'll create a prototype to present to the client as soon as possible |
| 6 | Development | Lack of back-end support | 3 | 1 | 3 | Expectations management with the client, making sure they understand what needs to be done to keep the application running well after the end of development |
| 7 | Estimation | Needs changed | 3 | 2 | 6 | Expectations management with the client, building a modular app so feasible changes could occur |

### Development

We'll develop the requested app using Android Studio IDE, and it will be tested on multiple devices, both virtual and physical. The database in question will be the one that the hospital uses as we have little to no influence over that parameter.

## Tools
[Android Studio IDE](https://developer.android.com/studio/index.html)

## Deployment
[Heroku](https://www.heroku.com/)

## Version Control
[git](https://git-scm.com/) and [github](https://github.com/yakirwin/lev-isha)

## Coding Convention
[Google's android coding convention](https://source.android.com/source/code-style.html#java-style-rules)

### Initial Architecture

![Deployment Diagram](https://github.com/yakirwin/lev-isha/blob/master/raw_materials/Initial%20Architecture.png?raw=true)

### Testing Strategy

Various tests will be comprised, both by hand and automated, as we need to be able to test our app on wide range of devices, with various screen sizes, pixel densities, and OS versions.
Each feature will be thoroughly tested to ensure a stable application.
