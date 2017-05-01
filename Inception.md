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

|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 | New Technology | Medium | Take an online Mean course<br/> Build Prototype |
| 2 | Machines Breaking | High | Back up all the data |
| 3 | Time Shortage | Medium | Coordinate expectations with the client as to this project's scope and our capabilities regarding our available time, it's important to be realistic as to what we can achieve in our short time. |
| 4 | Lack of coordination between group members | Medium | clear distribution Of work between group members while keeping a healthy communication between us |
| 5 | The client is unsure of what he wants | Medium | write a program as modular as possible to enable future changes easily, also create a somewhat functional prototype to present to the client as soon as possible |
| 6 | Lack of backend support | High | coordinating expectations with the client, making sure they understand what needs to be done to keep the application running well after the end of development |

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
