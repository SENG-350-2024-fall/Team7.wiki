The following sections describe the changes we made to the existing Mister Ed System Description and UML Diagrams. Each section explains why we did or did not make changes for this milestone, and, if we did make changes, describes how that section was changed.

# System Description
We decided that the following aspect of our system, although desirable in an ideal solution, would not be feasible for us to implement for this project.

**Communicating with ED databases**: although this would be the ideal implementation for the system, we have decided that it isn't feasible for our system to communicate with external DBs. Instead, we will simulate communication by hard-coding wait times and capacity percentages.

# UML Diagrams


## Activity Model - Lachlan
The activity model for Milestone 2 remained unchanged because the core workflow and interactions between the system's actors and components stayed consistent with the initial design. The foundational processes—such as user authentication, triage assessment, database access, and the flow of patient and system information—continued to align with the project’s requirements and objectives. As a result, there was no need to modify the roles or responsibilities assigned to each component. Maintaining the same diagram reflects that our system’s architecture was well-planned and resilient enough to handle additional features or refinements without requiring structural changes to the overall interaction flow.

![swimlaneM2](https://github.com/user-attachments/assets/074fa3ef-2cb2-4e2d-890b-ecae9b597fbb)

## Class Model
The class model was updated for this iteration as during system implementation we discovered there were important class attributes that were required in the system code but not documented in the class model. The changes required where additional attributes in the Patient and Triage classes. We realized that the Mister Ed system and Medical Staff would require more information about patients than what was provided currently to make accurate assesments on whether the patient should go to the hospital. The additional attributes added to Patient were PriorMedicalConditions, Allergies, and CurrentMedications. The additional attributes added to Triage were SymptomType, SymptomAffectedArea, and SymptomDuration, while the more general Symptoms attribute was removed. The updated diagram can be seen in Figure X.

![Updated Class Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/ClassDiagram.png)

**Figure X:** The updated version of the Class Diagram for the Mr Ed system.

## Collaboration Model
We modified the Call Centre Employee Collaboration model by removing action 1.4: "Notify of Incoming Patient", which led to an External DB, to be in line with the updated system description. The updated diagram can be seen in Figure 1.

![Updated Call Centre Employee Collaboration Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/CollaborationDiagrams/CallCentreCollabUpdated.png)

**Figure 1:** The updated version of the Collaboration Diagram for the Call Center Employee actor.

## Component Model
We modified the Call Centre Employee Collaboration model by removing the "External ED" subsystem to keep it in line with the updated system description. The updated diagram can be seen in Figure 2.

![Updated Component Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/ComponentDiagramUpdated.png)

**Figure 2:** The updated version of the Component Diagram for the Mister Ed system.


## Data Flow Model - Tay + Lachlan


## Deployment Model - Luca

The deployment model diagram was updated for this iteration to reflect the a simpler approach due to time and budget constraints. These constraints required us to eliminate the Python business logic layer and database connection wrapper. Instead we modified our approach by going through the Appwrite service and using their API in order to execute database queries.  The update diagram can be seen below in figure X.

![Deployment Model](https://github.com/SENG-350-2024-fall/Team7/blob/main/DeploymentDiagram.png)

**Figure X:** The updated version of the Deployment Model for the Mr Ed system.

## Entity Relationship Model - Paisley
The entity relationship model was updated for this iteration as during system implementation we discovered there were important class attributes that were required in the system code but not documented in the class model. These changes made to the class model required extra attributes to be stored in the database, affecting the ERD. The additional attributes added to Patient were PriorMedicalConditions, Allergies, and CurrentMedications. The additional attributes added to Triage were SymptomType, SymptomAffectedArea, and SymptomDuration, while the more general Symptoms attribute was removed. The updated diagram can be seen in Figure X.

![Updated Entity Relationship Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/ERD.png)

**Figure X:** The updated version of the Entity Relationship Diagram for the Mr Ed system.

## Sequence Model - Luca

There was no changes made to the sequence models since they still properly reflect the intended system design.  There are inconsistencies with the code at this current milestone but that is due to the database not being fully implemented yet for all the sequences.  There may be later changes to these required once we code the transaction sequences between the system and the database.

## State Machine Model - Tay

