# Mister Ed Sequence Diagrams

The sequence diagrams for the Mister Ed medical information system visualize the sequence of actions taken by different actors in order to complete various use cases. The diagrams focus on the manner and order with which the actors interact with the system to fulfill a task.

Figure 1 goes over the task of a Patient completing the virtual triage. First, the patient clicks the “Start Virtual Triage” button, and they are shown the triage page with a list of questions. Then, they fill in their responses and click the “Finish Triage” button. The triage is then stored in the database for documentation, and a recommendation is provided to the patient.

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/PatientTakesTriage.png)  
**Figure 1:** A sequence diagram showing the completion of a virtual triage.

Figure 2 describes the process of a Medical Staff member viewing triage results. First, the Medical Staff member chooses “View Triage Queue”, and the Mister ED system gets the list from the database and displays it. They then choose a specific triage to view and a request is sent to the database to get a summary of the triage. This summary is then displayed to the Medical Staff.

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/MedicalStaffViewsTriage.png)  
**Figure 2:** A sequence diagram showing a medical staff member viewing virtual triage results.

Figure 3 goes over the process of a call center employee viewing a patient in the call queue. First, the call center employee chooses to view the queue, and the Mister ED system queries the database for the current queue and displays it. Then, the call center employee chooses a specific item from the queue to view information about the call. This request is sent through Mister ED to the DB and is then displayed to the call center employee.

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/CallCenterEmployeeViewsNext.png)  
**Figure 3:** A sequence diagram showing a call center employee viewing a patient in the call queue.

Figure 4 shows the process for a patient looking for nearby EDs. The patient chooses to “Browse Eds” and the system fetches a table of all hospitals from the database and computes which EDs are closest to the patient. The patient is then displayed a list of nearby EDs.

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/PatientQueriesNearbyHospitals.png)  
**Figure 4:** A sequence diagram showing a patient looking for nearby EDs.

Figure 5 outlines the process of a patient updating their personal information. First, the patient clicks the “Profile” icon and the system fetches their profile information from the database and displays it to the patient. The patient then edits the profile information that they would like to change and clicks the “Update” button. The system then updates the database with this new information, and a message is returned to the patient indicating whether the update succeeded.

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/PatientUpdatesInformation.png)  
**Figure 5:** A sequence diagram showing a patient updating their personal information.