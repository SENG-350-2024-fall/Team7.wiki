# Mister Ed Deployment Diagram

The below deployment diagram illustrates the physical architecture of the planned Mister Ed system.  It also shows the distribution of processing and how the software and hardware components of the system connect. 

![Deployment Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/DeploymentDiagram.png)

**Figure 1:** A deployment diagram showing the software and hardware architecture of the system.

As can be seen the user will connect to the React Application by visiting our website. Then the React application will communicate with the Python Business Logic Service using a RESTful API. The Python Business Logic Service will connect to the Database Server using a database connection wrapper that psycopg2.### 