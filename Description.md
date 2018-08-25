## Purpose
The front-end's responsibility is to act as an interface for hackathon personnel.  
These include:
* Hackers
* Organizers
* Directors
* Sponsors
* Judges

## Structure
The app has Dashboard behavior, where a user can have access to information and interactivity panels.  A generic example mock-up is shown below, but this is not necessarily how the dashboard currently looks.
![dashboardmockup](https://user-images.githubusercontent.com/14167519/44175678-f2087c80-a0b4-11e8-8c05-f29320f56d57.jpg)

For structural purposes, it's helpful to think of each Box as an individual component.  Components are rendered in the Dashboard Area (in purple) depending on state.  

## Registration Process

Users register by creating a new account in LCS and submitting filled out info. 
There are a total of 17 fields in the use form to fill out.  In order for a user to be considered for HackRU, they must also acknowledge the MLH Data Sharing and Code of Conduct agreements.

Hence we can model this as the following: