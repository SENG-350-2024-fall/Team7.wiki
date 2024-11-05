# Architecture Tactics - Availability

Availability is a critical quality attribute for the Mister Ed system. Any unexpected downtime would, at best, result in frustrated patients and medical staff and, at worst, could delay or prevent people from getting necessary emergency care. To ensure our system is as available as possible, we came up with a set of questions:
- How can we account for unexpected user behaviour?
- How can we detect system outages or failures?
- How can we address system outages or failures?
- How can we monitor and address slowdown? Can we use this to predict failures?
- How can we account for flaky behaviour?

To address these questions, we decided to implement the architecture tactics outlined in the following sections. 

Once implemented, we can test whether this quality attribute will be met by allowing the system to run for at least a week, then calculating the achieved Availability Percentage: $Availability$ = 100% x $(TotalTime - Downtime)/TotalTime$. Our objective would be to achieve an availability of at least 98%.

## Exception Handling

To help address unexpected user behaviour when using the "Find Nearest Emergency Department" functionality we decided to use exception handling.

The unexpected behaviour handled is when the patient doesn't allow the system to access their current location from their browser. In the previous design this would result in the patient not being able to the "Find Nearest Emergency Department" functionality.  We decided to handle this by adding the option for the patient to type in their current location.  We then implemented a try/except block to attempt getting a patient's current location from the browser, and if that fails then it notifies them that they must type in their location.


## Heartbeat
We are implementing a heartbeat mechanism for the database connection within the Mister Ed system to enhance reliability and ensure continuous access to patient and waitlist data. This feature will involve periodic "heartbeat" signals from the application layer to the database, confirming that the connection is active and functioning. In the event of a missed heartbeat, indicating a possible connection issue, the system will automatically trigger an alert or switch to a backup database if available. This proactive measure will reduce downtime, minimize disruptions in data availability, and maintain the seamless flow of information essential to Mister Ed’s patient triaging and waitlist services.


## Redundant Spare
To help address system outages or failures, we will introduce a Redundant Spare in the form of an extra database. We plan to implement it using active redundancy, where both the active database and "Hot Spare" get updated synchronously. We decided not to use a cold spare due to the importance of keeping patient medical information updated. The Hot Spare would act as a failsafe in the event of the original database going offline due to a malicious attack or other unexpected failure: in this case, the spare could be activated to ensure minimal downtime, and would not result in any information being lost. 

Due to time constraints and how difficult it was to set up just a single database, we have decided that it would not be feasible to implement this tactic during this milestone.

## Monitor
In order to monitor and address slowdowns we developed the monitoring of login time for users of the Mr Ed system. This measure will provide the system admins a gauge of if the site has slowed down compared to usual. Average login time increasing suddenly by a large amount could indicate the system is under stress it is not able to handle and may fail soon. Logging in is an essential part of the Mr Ed system as no actions can be taken by any user before logging in so it is a process that can be consistently measured which is why we chose to monitor it. 

The monitor tactic was implemented by recording each user's login time and recalculating the average to determine the average login time for all users. Login time is measured between the user clicking the "Log in" button and the UI loading on the next page. This average is displayed to admin accounts to ensure they are able to check site status and slowdowns.

## Retry 
To account for flaky behavior, we implemented a retry mechanism within critical parts of the Mister Ed system, such as the triage results page. This tactic helps mitigate issues caused by transient errors, network instability, or temporary service unavailability. By automatically retrying failed operations a predefined number of times before alerting the user or system admin, we reduce the likelihood of service disruption due to intermittent failures. This approach not only enhances user experience by reducing the impact of momentary glitches but also ensures that essential functions, such as accessing patient information or updating waitlists, are consistently available. Additionally, setting exponential backoff on retries helps prevent system overload by spacing out attempts during high-demand periods.