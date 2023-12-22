This page shows the all the information about the meetings, such as how we are organizing for the next milestone or the decisions taken.
# Kick-off Meeting ‐ 23/10/2023
The duration of this meeting is 2 hours and 50 minutes. The objective is to set a day of the week for meetings and to define the functional requirements.  
We have decided to divide the document into three systems. We have agreed that there will be two components of the group per system.  
The day of the meeting chosen by the team is Saturdays in the afternoons. Furthermore, the roles inside the group has been set.  
  
Attendance:
* Felipe
* Javier
* Marcos
* Manuel
* Boran
* Cenk
* Carmen
  
----  
  
# Meeting #1 - 24/10/2023  
The aim of this meeting is determining the final functional requirements. For the initial iteration (It0), we will start dividing these requirements by each of the modules and explain them individually. We are also going to relate each of them with a Use-Case and, after an analysis of the dependencies between them, we are going to assign a priority to each of them. As we consent in the last meeting, we will work in pairs. For this assignments the groups will be:  
 - FR from Module 1 - Event Management: Felipe Alcázar Gómez & Carmen Cabañas Bógalo
 - FR from Module 2 - Attendance: Alonso Crespo Fernández & Javier Alemany Abril
 - FR from Module 3 - Quality Services: Boran Demir & Cenk Karakas
 - FR from Module 4 - Queries: Marcos Redondo Madruga & Manuel Avilés Rodríguez

Attendance:
* Felipe
* Javier
* Marcos
* Manuel
* Boran
* Cenk
* Carmen
  
----  
  
# Meeting #2 - 13/11/2023 
It has had a duration of an hour and a half. Cenk has left the group and Alonso has joined up. The decisions taken are:
  1. Reorganizing working groups:
     + Carmen and Javier
     + Felipe and Alonso
     + Boran, Manuel and Marcos
  
  2. Redefining the modules, having three instead of four:
     + Teaching Event Organizer Module -> Used by Event Organizers.
     + Event Attendee Module -> Used by Event Attendees.
     + Educational Atendee Event Module -> Used by Event Managers.
  
  3. As the modules were changed, the functional requirements have been also redistributed.
    
For the next meeting, the goals to achieve are:
1. To do a requirement analysis
2. To set the number of iterations needed  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  
----  
  
# Meeting #3 - 17/11/2023  
 This meeting has lasted 3 hours. The main objectives of this meeting were finally declaring which are the use cases, setting their priorities and distributing some work.  
 1. Use Case Determination
    + In order to define each CUD, we had first to discuss which functional requirements could be grouped. In this way, we are able to reduce the number of FR from 17 to 11.
    + As it is said in the statement, we have set the relation 1 FR - 1 CUD, having a result of 11 use cases.
  
2. Priorities assignment
    + Once each use case is clearly defined, they must be linked to one iteration each. So as to do that, it is necessary to set a priority order.
    + The team has debated which are the dependencies between all the CUDs, having a final list of 11 iterations.
  
3. Work allocation  
   + We have different points we need to complete before starting iteration 1, such as:  
       - From Configuration Management: Indicate versioning, release plan, etc.  
       - From Quality Management: Explain how at least 3 quality characteristics can be introduced in our project.  
       - Determine a planning for the team to follow in order to have the project scheduled.  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  
----  
# Meeting #4 - 21/11/2023  
  This meeting has been made after Ismael's feedback, and it has had a duration of 3 hours. We have changed our minds about how the project is distributed in systems. The decisions taken are:  
   + The systems are 4: Server and 3 clients, each for the modules defined in previous meetings (Teaching Event Organizer, Event Attendee Module, Educational Atendee Event)   
   + The functional grouping was also wrongly defined, as we joined together FRs from different modules. So we need to work with the FRs defined per system.    
   + Different FRs from the same module have the same Use Case, so we have also put them together.  
   + As the FRs has been modified, iterations must be too.  
   + Each system must be a branch and, each of them needs to be split in several configuration branches: master, hotfixes, develop and feature.  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  
----
# Meeting #5 - 29/11/2023
  This meeting has lasted 15 minutes. The way of doing the class diagrams has been discussed. At first, we were designing them independently of each others. The decision taken is:
* The diagrams will be independently between systems. However, the ones belonging to the same system will be done incrementally.  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  
----
  
# Meeting #6 - 04/12/2023
  The duration of the meeting is approximately 20 minutes. It has also revolved around how to do the class diagrams at the Design Phase. We have agreed that:
* The domain of the server and the domain of the system will be split up in but still inside the same .vpp file.  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  
----

# Meeting #7 - 05/12/2023
  The duration of the meeting is approximately 1 hour and 30 minutes. This meeting was mainly focused on changing the approach on developing code:
* The code was not being properly developed, there was no pom file nor use of maven for each project on each system.
* The branches that contain code have been re-developed due to what was previously mentioned.
* Each system now contains a component which represents the three packages from it: Persistence, Domain and Presentation. This was done via a maven module.
* We noticed that previous commits might not be visible. Eclipse IDE seems to have removed them when pushing the new code to the corresponding branch.  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  
----
  
# Meeting #8 - 11/12/2023
  
This meeting has lasted an hour and a half. We have taken some relevant decisions:
* The development of the iterations is stopped.  
* We are going to focus on doing the testing and the release plan.  
* If we have some time left, then we will resume the development of the iterations.  
* We have also decided that we will increment the the mayor number in the version of our systems, given that we redevelop it on maven and we consider that is a big change to be taken into account.
  
  
Attendance:
* Felipe
* Javier
* Alonso
* Marcos
* Manuel
* Boran
* Carmen
  