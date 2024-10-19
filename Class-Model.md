# Mister Ed Class Model

The class diagram in Figure 1 describes the classes in the Mister Ed system involving multiple user roles, Patient, Admin, MedicalStaff, and CallCentreEmployee, which all inherit from the base User class. The system facilitates interactions between the users and key components, Triage, Waitlist, and Database. Patients can initiate the triage process and fill out the required information so that they can be provided recommendations from the system or medical staff. Admins oversee user accounts and the waitlist, while call center employees assist in coordinating between patients and the EDs. The Database class stores all user data, triage details, and waitlist information, in a central location ensuring smooth interaction between all the system components.

![Class Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/ClassDiagram.png)

**Figure 1:** A Class Diagram describing the Mister Ed system as a whole.