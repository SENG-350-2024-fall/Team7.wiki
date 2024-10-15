# Mister Ed Collaboration Diagrams

Each of the below collaboration diagrams outlines the interactions between system objects within tasks performed by a particular primary actor. Figure 1 focuses on tasks completed by the Patient actor, Figure 2 focuses on tasks completed by the Medical Staff actor, Figure 3 focuses on tasks completed by the Admin actor, and Figure 4 focuses on tasks completed by the Call Center Employee actor. Notably, all diagrams highlight a credential authentication message, which also detects what type of user is logging into the system.

![Component Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/CollaborationDiagrams/PatientCollabDiagram.png)

**Figure 1:** A collaboration Diagram describing how system objects interact within tasks performed by the Patient actor.

The Patient collaboration diagram highlights the interactions that allow them to complete their virtual triage (1.2), fetch ED load data and choose an appropriate ED (1.3), modify their own, personal data (1.4), and enter the call center queue (1.5).

![Component Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/CollaborationDiagrams/MedStaffCollabDiagram.png)

**Figure 2:** A Collaboration Diagram describing how system objects interact within tasks performed by the Medical Staff actor.

The Medical Staff collaboration diagram highlights the interactions that allow them to view patient medical information (1.2) and provide a recommendation to a triage patient (1.3).

![Component Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/CollaborationDiagrams/AdminCollabDiagram.png)

**Figure 3:** A Collaboration Diagram describing how system objects interact within tasks performed by the Admin actor.

The Admin collaboration diagram highlights the interactions that allow them to add a new user to the system (1.2), view user information and access (1.3), and modify a user's information and access (1.4 and 1.5).

![Component Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/CollaborationDiagrams/CallCentreCollabDiagram.png)

**Figure 4:** A Collaboration Diagram describing how system objects interact within tasks performed by the Call Center Employee actor.

The Call Center Employee collaboration diagram highlights the interactions that allow them to view patient information and triage results (1.2), take an incoming call from a patient in the call center queue (1.3), and warn an External ED about a patient's arrival.