# 1. Groups of Job
We have decided to dived ourselves in three gorups in order to work in a faster and easier way.
The groups are the following:
* Carmen and Javier
* Felipe and Alonso
* Boran, Manuel and Marcos 

# 2. Functional Requirements

After analyzing the statement of the proyect, we have conclude that the system has three different actors:

* Event Organizers -> Teachers or administrative and service staff.
* Event Managers -> Administrative and service staff.
* Event Attendees -> Students, teachers or administrative and service staff (Any member of the educational staff).

So we have stablished three different modules used by the different types of users:

* Teaching Event Organizer Module -> Used by Event Organizers.
* Event Attendee Module -> Used by Event Attendees.
* Educational Atendee Event Module -> Used by Event Managers.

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

***
## 2.4. Grouping Functional Requirements:
We have thought that it would be interseting to group the functional requirements that cover similar functionalities, in order to reduce the complexity the system.

* FR1 -> Handling event schedules                               
* FR2 -> Collect student attendance 
* FR3 -> Generate certificates of attendance 
* FR4 -> Launch and Manage surveys 
* FR5 -> Queries 
* FR6 -> Consult events 
* FR7 -> Register for a given event 
* FR8 -> Evaluate an event 
* FR9 -> Request a certificate of attendance 
* FR10 -> Assign Users to an Activity
* FR11 -> Genrate Reports
***
## 2.5. Mapping Functional Requirements

| FR   | UC   | Priority | Iteration | Objective                           |
|------|------|----------|-----------|-------------------------------------|
| FR1  | UC1  | 1        | 1         | Handling event schedules            |
| FR5  | UC5  | 2        | 2         | Queries                             |
| FR6  | UC6  | 3        | 3         | Consult events                      |
| FR7  | UC7  | 3        | 4         | Register for a given event          |
| FR10 | UC10 | 4        | 5         | Assign Users to an Activity         |
| FR2  | UC2  | 5        | 6         | Collect student attendance          |
| FR3  | UC3  | 6        | 7         | Generate certificates of attendance |
| FR4  | UC4  | 6        | 8         | Launch and Manage surveys           |
| FR8  | UC8  | 7        | 9         | Evaluate an event                   |
| FR9  | UC9  | 7        | 10        | Request a certificate of attendance |
| FR11 | UC11 | 7        | 11        | Generate Reports                    |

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

The planification goes as follows:

<img width="741" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/a4eefb09-4467-4089-9ec3-256b13b187b9">
<img width="1223" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/d2db03a1-7c44-4bc2-976f-7a6c1ec64c73">
<img width="1197" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/28f5b014-01bb-42ef-9c4d-20a4ec71a159">
<img width="1197" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/88641148-f04c-4dc3-8822-4acc8f270f92">
<img width="939" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/ea665634-f95a-4198-b440-db94a14c194a">

To get a clearer image from it, the next excel has been used:

[planning_schedule.xlsx](https://github.com/MarcosRM02/ISO2-2023-A03/files/13438308/planning_schedule.xlsx)


## 3.1 Budget

We have estimated the total cost of the project by means of counting the hours needed for each every iteration. It has to be taken into account that the iteration 0 has a cost of 1000€ and the last one has a cost of 2000€. Furthermore, this is the cost per hour of each employee:
* Requirement Managers: 100 €/hour
* Analyst: 90 €/hour.
* Designer: 60 €/hour.
* Implementer: 30 €/hour.
* Tester: 20 €/hour.

The resultant table for the cost is the following:

<img width="369" alt="image" src="https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/a326e762-518d-4d57-898a-b1395b0f2496">

This leaves a total cost of: 33200€

## 3.2 General diagrams

Event Organizer System (S1):

![WhatsApp Image 2023-11-22 at 12 13 45](https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/eb6340f9-bddd-4285-83f1-75948875619e)

Event Attendee System (S2):

![WhatsApp Image 2023-11-22 at 12 23 40](https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/d68c430b-aef5-49be-8104-02439a520817)

Atendee Event System (S3):

![WhatsApp Image 2023-11-22 at 12 31 08](https://github.com/MarcosRM02/ISO2-2023-A03/assets/100356318/b2503bbf-69ce-4df7-8815-7480f0923d44)


