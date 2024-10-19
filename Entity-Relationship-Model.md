# Mister Ed Entity Relationship Model

The Entity Relationship Model in Figure 1 describes the data and their relationships in the Mister Ed system involving multiple entities, Patient, Admin, MedicalStaff, and CallCentreEmployee, which all inherit from the base User entity as well as the Waitlist and Triage entities. The diagram is representative of how the system database will be structured to hold data in terms of primary and foreign keys so entity instances can be referenced in terms of their relationships. The key relationships in this diagram are between Patient and Waitlist, Patient and Triage, and MedicalStaff and Triage. Each Patient can be on or zero or one Waitlists, while each Waitlist can have zero to many Patients on it. Each Patient can have begun zero to many Triages, and each Triage relates to exactly one Patient. Each MedicalStaff recommends a treatment for many Triages, but a Triage only receives a recommendation from zero or one MedicalStaff.

![Entity Relationship Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/ERD.png)

**Figure 1:** An Entity Relationship Diagram highlighting the relationships between types of data.