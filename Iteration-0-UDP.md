## 1. Groups of Job
We have decided to dived ourselves in three gorups in order to work in a faster and easier way.
The groups are the following:
* Carmen and Javier
* Felipe and Alonso
* Boran, Manuel and Marcos 

## 2. Functional Requirements

After analyzing the statement of the proyect, we have conclude that the system has three different actors:

* Event Organizers -> Teachers or administrative and service staff.
* Event Managers -> Administrative and service staff.
* Event Attendees -> Students, teachers or administrative and service staff (Any member of the educational staff).

So we have stablished three different modules used by the different types of users:

* Teaching Event Organizer System (S1) -> Used by Event Organizers.
* Event Attendee System (S2) -> Used by Event Attendees.
* Educational Atendee Event System (S3) -> Used by Event Managers.

***
## 2.1. Functional Requirements of Teaching Event Organizer System (S1):
* S1.FR1 -> Handling event schedules
* S1.FR2 -> Collect student attendance
* S1.FR3 -> Generate certificates of attendance
* S1.FR4 -> Launch and Manage surveys
* S1.FR5 -> Manage queries
***
## 2.2. Functional Requirements of Event Attendee System (S2):
* S2.FR6 -> Consult events
* S2.FR7 -> Add events and Create alarms
* S2.FR8 -> Register for a given event
* S2.FR9 -> Evaluate an event
* S2.FR10 -> Request a certificate of attendance
* S2.FR11 -> Perform queries
* S2.FR12 -> Request and Collect attendance
***
## 2.3. Functional Requirements of Educational Atendee Event System (S3):
* S3.FR13 -> Assign students
* S3.FR14 -> Assign teachers
* S3.FR15 -> Generate reports of the organizational activity
* S3.FR16 -> Generate reports on the attendance activity
* S3.FR17 -> Generate reports on the results of quality surveys

> ***
> ## 2.4. Grouping Functional Requirements:
> We have thought that it would be interseting to group the functional requirements that cover similar functionalities, in order to reduce the complexity the system.

> * FR1 -> Handling event schedules                               
> * FR2 -> Collect student attendance 
> * FR3 -> Generate certificates of attendance 
> * FR4 -> Launch and Manage surveys 
> * FR5 -> Queries 
> * FR6 -> Consult events 
> * FR7 -> Register for a given event 
> * FR8 -> Evaluate an event 
> * FR9 -> Request a certificate of attendance 
> * FR10 -> Assign Users to an Activity
> * FR11 -> Genrate Reports
> ***
> ## 2.5. Mapping Functional Requirements

> | FR   | UC   | Priority | Iteration | Objective                           |
> |------|------|----------|-----------|-------------------------------------|
> | FR1  | UC1  | 1        | 1         | Handling event schedules            |
> | FR5  | UC5  | 2        | 2         | Queries                             |
> | FR6  | UC6  | 3        | 3         | Consult events                      |
> | FR7  | UC7  | 3        | 4         | Register for a given event          |
> | FR10 | UC10 | 4        | 5         | Assign Users to an Activity         |
> | FR2  | UC2  | 5        | 6         | Collect student attendance          |
> | FR3  | UC3  | 6        | 7         | Generate certificates of attendance |
> | FR4  | UC4  | 6        | 8         | Launch and Manage surveys           |
> | FR8  | UC8  | 7        | 9         | Evaluate an event                   |
> | FR9  | UC9  | 7        | 10        | Request a certificate of attendance |
> | FR11 | UC11 | 7        | 11        | Generate Reports                    |
> ***

## 2.4. Mapping Functional Requirements
| FR   | UC   | Priority | Iteration | Objective                                           |
|------|------|----------|-----------|-----------------------------------------------------|
| S1.FR1  | UC1  | 1        | 1         | Handling event schedules                            |
| S1.FR2  | UC2  | 2        | 2         | Collect student attendance                          |
| S3.FR13 | UC13 | 2        | 3         | Assign students                                     |
| S3.FR14 | UC13 | 2        | 3         | Assign teachers                                     |
| S2.FR8  | UC8  | 3        | 4         | Register for a given event                           |
| S2.FR7  | UC7  | 4        | 5         | Add events and create alarms                         |
| S1.FR3  | UC3  | 5        | 6         | Generate certificates of attendance                  |
| S1.FR4  | UC4  | 5        | 7         | Launch and manage surveys                            |
| S2.FR6  | UC6  | 5        | 8         | Consult events                                      |
| S2.FR9  | UC9  | 5        | 9         | Evaluate an event                                   |
| S1.FR5  | UC5  | 6        | 10        | Manage queries                                      |
| S2.FR10 | UC10 | 6        | 11        | Request a certificate of attendance                 |
| S2.FR11 | UC11 | 6        | 12        | Perform queries                                     |
| S2.FR12 | UC12 | 7        | 13        | Request and collect attendance                      |
| S3.FR15 | UC14 | 7        | 14        | Generate reports of the organizational activity    |
| S3.FR16 | UC14 | 7        | 14        | Generate reports on the attendance activity         |
| S3.FR17 | UC14 | 7        | 14        | Generate reports on the results of quality surveys  |

## 3. Planning

We have orginize our project by iterations. The planification goes as follows:

![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/72602215/8499ecab-27be-4766-9b89-9a8f733ab0e5)
![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/72602215/69b0222a-71c5-4293-b97b-36a2a74cc37c)
![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/146189820/08e832bf-2f2e-4a6d-a59c-c347b762fb6f)


To get a clearer image from it, the next excel has been used:

[planning_schedule.xlsx](https://github.com/MarcosRM02/ISO2-2023-A03/files/13438308/planning_schedule.xlsx)

## 4. General diagrams

Event Organizer System (S1):

![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/146189820/14cd9b94-52a8-4894-b73a-43464ed02745)

Event Attendee System (S2):

![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/146189820/f99a6e2d-637f-4328-be2e-1fb023032635)

Atendee Event System (S3):

![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/146189820/eee86641-a242-41e0-9955-a961be12685a)

Server System (S4):  

![image](https://github.com/MarcosRM02/ISO2-2023-A03/assets/146189820/4718ecab-05f1-4bdc-8e5a-733e34bb24de)



## 5. Budget

We have estimated the total cost of the project by means of counting the hours needed for each every iteration. It has to be taken into account that the iteration 0 has a cost of 1000€ and the last one has a cost of 2000€. Furthermore, this is the cost per hour of each employee:
* Requirement Managers: 100 €/hour
* Analyst: 90 €/hour.
* Designer: 60 €/hour.
* Implementer: 30 €/hour.
* Tester: 20 €/hour.

The resultant table for the cost is the following:

<img width="369" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/a326e762-518d-4d57-898a-b1395b0f2496">

This leaves a total cost of: 33200€


