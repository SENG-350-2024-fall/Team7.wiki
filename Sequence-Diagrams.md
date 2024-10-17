# Mister Ed Sequence Diagrams

The sequence diagrams for the Mister Ed medical information system visualize the sequence of actions taken by different actors in order to to fulfill use cases.  The diagrams focuses on the how and in what order the actors interact with each other to fulfill a task that the primary actor wants to perform.


## 1. Patient Takes Triage

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/PatientTakesTriage.png)  
*Figure 1: Patient Takes Triage*

**Description**:  
The Patient clicks the “Start Virtual Triage” button, and they are shown the triage page with a list of questions. The Patient fills in their responses and then clicks the “Finish Triage” button. The triage is then stored in the database for documentation, and a recommendation is provided to the Patient.

---

## 2. Medical Staff Views Triage Results

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/MedicalStaffViewsTriage.png)  
*Figure 2: Medical Staff Views Triage Results*

**Description**:  
Medical Staff chooses “View Triage Queue”, and the Mister ED system gets the list from the database and displays it. They then choose a specific triage to view and a request is sent to the database to get a summary of the triage. This summary is then displayed to the Medical Staff.

---

## 3. Call Center Employee Views Next Patient in Queue

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/CallCenterViewsNext.png)  
*Figure 3: Call Center Employee Views Next Patient in Queue*

**Description**:  
Call Center Employee chooses to view queue, and the Mister ED system queries the database for the current queue and displays it. Then the Call Center Employee chooses a specific item from the queue to view information about the call. This request is sent through Mister ED to the DB and is then displayed to the Call Center Employee.

---

## 4. Patient Queries for Nearby Hospitals

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/PatientQueriesNearbyHospitals.png)  
*Figure 4: Patient Queries for Nearby Hospitals*

**Description**:  
The Patient chooses to “Get Nearest Hospitals” and Mister ED fetches a table of all hospitals from the database and computes which hospitals are closest to the Patient. The patient is then displayed a list of nearby hospitals.

---

## 5. Patient Updates Their Information

![Sequence Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/SequenceDiagrams/PatientUpdatesInformation.png)  
*Figure 5: Patient Updates Their Information*

**Description**:  
The Patient clicks the “Profile” icon and Mister ED fetches their profile information from the Database and displays it to the Patient. The Patient then edits the profile information that they would like to change and clicks the “Update” button. Mister ED then updates the Database with this new information, and a message is returned to the Patient indicating whether the update succeeded.
