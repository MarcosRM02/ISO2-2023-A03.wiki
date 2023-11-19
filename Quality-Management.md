[Meeting #3](Meetings/Meeting #3 - 17/11/2023)



This section will show the quality characteristics that we have chosen in the meeting 3 in order to implement them in our software product. As our software system is thought to be multiuser and it works with personal data, we have decided that two principal aspects
of our product will be authenticity and confidentiality. Modularity has been chosen because it makes easier the development of the software due to dividing the system in smaller pieces.


# Confidentiality
It is one of the main characteristics in terms of security of a software product. It is in charge of hiding and protecting sensitive information from being accessed, shared, modified or badly use by non-authorized people. In order for his feature to be reached, we need to identify at the **Analysis** phase which is the sensitive data that our system will handle, such as the personal information of administrative people, teachers or students. It is also necessary to spend some time with this quality characteristic at the **Implementation** phase, as there must be secure accessing controls and data encryption. Finally, the proper functioning of this feature must be checked and revised at **Testing** and **Maintenance** phases.


#  Authenticity
It belongs to **Design** and **Implemetation** phases. It is refered to the verify of the users identity and the data integrity.
This quality characteristic must be taken into account at the firsts phases of the project, including it in the iteration 0 of it.  
Although it is thought to be implemented at the beginning of the project,it is necesary to have a **maintenance** every concret period of time.  
Implementing authenticity in our software means to create a system which can ensure that the appropiate person can access to the system and to the correct information.This implies to protect the information,force the user to use secure passwords and reviewing it in order to detect and correct security problems.  We will take into account this quality feature to ensure users don't encounter issues while performing their roles within the software, by protecting various sources such as the information used by the program or the software's structure through **Maintenance** phase.


# Modularity
This quality characteristic belongs to the **Mantenibility** section of the software. It is refered to the division of the product into smaller independent pieces, called modules or components, that perform specific functions. This characteristic is added when the system architecture is defined, which is at iteration 0. To reach the aim of this feature, it is necessary to establish a specific functionality per module with the least level of dependency with other modules (Independency), trying to hide internal details and creating simply interfaces. Moreover, when reaching the **Implementation** phase, modules can be reused, and even, if they are well-structured, it can be reduced the time needed to implement new characteristics and, at the **Testing** phase, detecting and correcting errors. 