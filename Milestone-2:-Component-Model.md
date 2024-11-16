# Mister Ed Component Diagram

The component diagram in Figure 1 describes the various dependencies between components of the Mister Ed system. Notably, the system UI is divided into four different UIs: one for each of the intended user types. The Admin UI depends on the internal database to view modify and modify database tables that correspond to all types of users. The Patient UI depends on the Virtual Triage and ED waitlist components to both request aid and facilitate the job of the Medical Staff, who view the patient database tables to review medical data and provide accurate treatment recommendations to patients. The Database component also depends on External ED data to calculate the load for a given ED. Finally, the Call Center UI needs to view the ED waitlist, send and receive calls from users via a Phone Service subsystem, and notify external EDs of patients' estimated arrival times.

![Component Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/ComponentDiagram.png)

**Figure 1:** A Component Diagram that outlines a top-level view of the Mister Ed system.
