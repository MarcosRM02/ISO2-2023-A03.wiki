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

Each of those modules is going to have a set of **Functional Requirements**, which are:

***
## 2.1. Functional Requirements of Teaching Event Organizer Module:
* FR1 -> Handling event schedules
* FR2 -> Collect student attendance
* FR3 -> Generate certificates of attendance
* FR4 -> Launch and Manage surveys
* FR5 -> Manage queries
***
## 2.2. Functional Requirements of Event Attendee Module:
* FR6 -> Consult events
* FR7 -> Add events and Create alarms
* FR8 -> Register for a given event
* FR9 -> Evaluate an event
* FR10 -> Request a certificate of attendance
* FR11 -> Perform queries
* FR12 -> Request and Collect attendance
***
## 2.3. Functional Requirements of Educational Atendee Event Module:
* FR13 -> Assign students
* FR14 -> Assign teachers
* FR15 -> Generate reports of the organizational activity
* FR16 -> Generate reports on the attendance activity
* FR17 -> Generate reports on the results of quality surveys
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












