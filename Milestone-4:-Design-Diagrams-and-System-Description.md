The following sections describe the changes we made to the existing Mister Ed System Description and UML Diagrams. Each section explains why we made changes for this milestone, and, if we did make changes, describes how that section was changed.

# System Description **THIS NEEDS TO BE CHANGED
We decided that the following aspect of our system, although desirable in an ideal solution, would not be feasible for us to implement for this project.

**Communicating with ED databases**: although this would be the ideal implementation for the system, we have decided that it isn't feasible for our system to communicate with external DBs. Instead, we will simulate communication by hard-coding wait times and capacity percentages.

# UML Diagrams


## Database Use Case Diagram

The use case model for the database actor was updated for this iteration as during system implementation we discovered that we were giving the database too much responsibility. We decided that the system design would be better served using a separation of concerns. We removed the "Calculate ED Wait Time and Capacity", and "Send Call Center ED Update" uses cases. These were removed as other parts of the system could do those actions more reliably and if the database failed it would not prevent those use cases from occurring. We add the use case "Store ED Wait Time and Capacity" As that was more in line with the other responsibilities of the database. The updated use case diagram can be seen in Figure 1 and the use cases in Tables 1-4.

![Use Case Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/UCDs/Database_UCD_new.png)

**Figure 1:** A Use Case Diagram describing the Mister Ed system from the perspective of the System Database actor.

<br>

##### **Table 1**: Store Patient Information Use Case.

| Use Case                | Store Patient Information     |
|-------------------------|-------------------------|
| **Description**             | Store any information inputted by a patient for later reference. |
| **Actors**                  | - System Database (primary) <br> - Patient |
| **Assumptions**             | - Patient does not yet have an account. <br> - Patient has an internet connection. |
| **Steps**                   | 1. Patient provides their Name, Contact Information, Username, Password, and Personal Health Number during account creation. <br> 2. The provided encrypted information is passed to the system database. <br>  3. The database decrypts the information. <br> 4. A new entry is created in the accounts table in the database. <br> 5. The patient information is stored in that entry. | 
| **Non-Functional**  | **Security**: The data provided is sensitive and must be encrypted so that it cannot be intercepted and read. |
| **Issues**                  | - What if the patient does not provide all the required information fields? |

<br>

##### **Table 2**: Store Questionnaire Responses Use Case.

| Use Case                | Store Questionnaire Responses     |
|-------------------------|-------------------------|
| **Description**             | Store any responses to the triage questionnaire from the patient in the system database. |
| **Actors**                  | - System Database (primary) |
| **Assumptions**             | - Patient has an account. <br> - The patient has just submitted a triage questionnaire. <br> - Patient has an internet connection. |
| **Steps**                   | 1. The provided encrypted questionnaire questions and answers are passed to the system database. <br>  3. The database decrypts the information. 4. A new entry is created in the questionnaire table in the database. <br> 5. The patient username is used as the key and each response to a question is stored in a separate column. | 
| **Non-Functional**  | **Security**: The data provided is sensitive and must be encrypted so that it cannot be intercepted and read. |
| **Issues**                  | - What if the patient does not answer all questions? |

<br>

##### **Table 3**: Store Recommendations Responses Use Case.

| Use Case                | Store Recommendation Responses     |
|-------------------------|-------------------------|
| **Description**             | Store any recommendation results to the patient triage questionnaire in the system database. |
| **Actors**                  | - System Database (primary) |
| **Assumptions**             | - The patient has an account. <br> - The patient has submitted a triage questionnaire. <br> - Mister Ed system or Medical Professional have submitted recommendations. |
| **Steps**                   | 1. The provided encrypted recommendations are passed to the system database. <br>  3. The database decrypts the information. 4. A new entry is created in the recommendation table in the database. <br> 5. The patient username and questionnaire ID are used as the key and the recommendation and source of recommendation are stored in that entry. | 
| **Non-Functional**  | **Security**: The data provided is sensitive and must be encrypted so that it cannot be intercepted and read. |
| **Issues**                  | - What if the recommendation came from a Medical Professional, should their name be added to the database entry? |

<br>

##### **Table 4**: Store Wait Time and Capacity Use Case.

| Use Case                | Store ED Wait Time and Capacity     |
|-------------------------|-------------------------|
| **Description**             | Store an ED's current wait time and capacity percentage from waiting room records. |
| **Actors**                  | - System Database (primary) <br> |
| **Assumptions**             | - System Database waiting room records have been recently updated. <br> - The system has calculated new wait times and capacities |
| **Steps**                   | 1. The provided encrypted wait time and capacity of an ED are passed to the system database. <br>  3. The database decrypts the information. 4. The ED is used as a key to access the ED Information table <br> 5. The Wait Time and Capacity are stored in that entry. | 
| **Non-Functional**  | **Security**: The data provided is sensitive and must be encrypted so that it cannot be intercepted and read. |
| **Issues**                  | - What if the new additions overwrite more recent data, due to a concurrency issue? |



## Deployment Diagram

We updated our deployment diagram to include an External ED service in order to be able to communicate with the ED's to inform them that a patient is coming in.  Then we also realized that we wanted to include a Telephony API so that Call Center Employee's are able to call patients directly from the application.  

![Use Case Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/DeploymentDiagram.png)

**Figure 2:** The updated Deployment Diagram including the External ED service and the Phone API.