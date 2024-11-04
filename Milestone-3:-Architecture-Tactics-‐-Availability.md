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


## Heartbeat (addresses question 2, above)


## Redundant Spare
To help address system outages or failures, we will introduce a Redundant Spare in the form of an extra database. We plan to implement it using active redundancy, where both the active database and "Hot Spare" get updated synchronously. We decided not to use a cold spare due to the importance of keeping patient medical information updated. The Hot Spare would act as a failsafe in the event of the original database going offline due to a malicious attack or other unexpected failure: in this case, the spare could be activated to ensure minimal downtime, and would not result in any information being lost. 

Due to time constraints and how difficult it was to set up just a single database, we have decided that it would not be feasible to implement this tactic during this milestone.

## Monitor (addresses question 4, above)


## Retry (addresses question 5, above)