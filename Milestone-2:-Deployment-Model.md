# Mister Ed Deployment Diagram

The deployment diagram in Figure 1 illustrates the physical architecture of the planned Mister Ed system.  It also shows the distribution of processing and how the software and hardware components of the system connect. 

![Deployment Diagram](https://github.com/SENG-350-2024-fall/Team7/blob/main/DeploymentDiagram.png)

**Figure 1:** A deployment diagram showing the software and hardware design of the system.

As can be seen the user will connect to the React Application by visiting our website. Then the React application will communicate with the system database through the Appwrite service and API.  It also includes the ability to communicate with an External ED system, and a Telephony API for the Call Center.