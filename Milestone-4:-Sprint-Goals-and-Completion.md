## Original Goals for First Implementation Sprint (Milestone 2)
- Gain an understanding of React fundamentals in order to build a website application.
- Create a framework workflow from a patient user's perspective: start with a tentative Figma workflow and convert to a React-based website application.
- Come up with an outline or code skeleton that can be filled in with details for each page in the patient workflow.
- Make a template for triage questions that takes user input and stores it in a .json database.
- Create mock ED load data that the patient can view.
- Allow a user to add themselves to an ED waitlist and store their information in the database.

## Project Status After First Implementation Sprint (Milestone 2)
- Gained an understanding of React fundamentals necessary in order to build a website application.
- Used Figma in order to create a framework workflow from a patient user's perspective.  
- Created a code skeleton with the a consistent header, footer, and general structure for each page. 
- Made a template for triage questions that takes user input. We pushed off storing it in a database to the next milestone.
- Created a page for viewing nearby ED's and mocked ED load data.
- Prototyped the ability for the user to add themselves to an ED waitlist. We pushed off storing it in a database to the next milestone.

## Shifted Goals in First Implementation Sprint (Milestone 2)
The only uncompleted goal in this sprint was implementing and using a simple database. Due to the time it took to create the functionality we wanted to have implemented in the first sprint we ran out of time to add a database. It was simpler to rely on hardcoded data temporarily until the site's functionality was more refined. We ended up connecting the site to a SQL database in Milestone 3, but then decided that using that database throughout the code was out of scope for the project due to the complications it added by requiring all team members to be connected to a central database. We ended up finally implementing and using a JSON database in Milestone 4.

## Original Goals for Second Implementation Sprint (Milestone 3)
- Implement functionality for the medical staff and admin user use cases.
- Look into moving some parts of the app into a back-end (e.g., the database).
- Allow medical staff to view mock patient information along with user-entered triage information from the database.
- Allow admin users to view and modify patient information by interacting with the database.

## Project Status After Second Implementation Sprint (Milestone 3)
- Implemented functionality for the medical staff and admin user use cases.
- Updated login page to handle routes to all 3 now implemented user types.
- Created and initialized backend with database.
- Further refined features implemented in Milestone 2.
- Implemented availability tactics and design patterns.
- Allow medical staff to view mock patient information along with user-entered triage information from hardcoded data.
- Allow admin users to view and modify patient information by interacting with hardcoded data.

## Shifted Goals in Second Implementation Sprint (Milestone 3)
Having a working database was again pushed in this sprint. We were able to get a SQL database up and running but not use it throughout the code as it was difficult to have all members access the database. We ended up pushing this task to milestone 4 where we decided a JSON database would be better for this project.

## Goals for Third Implementation Sprint (Milestone 4)
- Add functionality for call center employee user use cases.
- Allow call center users to accept calls and view patient symptoms, as well as contact nearby EDs.
- Improve and flesh out existing use case workflows by adding branching paths and more detail to, e.g., triage recommendations.
- Remove hard-coded data and switch to relying on database for all information.
- Ensure smooth integration between components.
 
## Project Status After Third Implementation Sprint (Milestone 4)
- Added all call center employee use case functionality, including accepting calls and viewing patient information.
- Extended triage recommendations functionality and accuracy.
- Moved all hard-coded sample data into a JSON database.
- Ensured smooth integration between components.

## Overall Project Completion
After Milestone 4 we have fully implemented the Mister Ed system as we intended. There were a few changes to our system architecture compared to what was originally planned which can be viewed in [Milestone 3: Design Diagrams and System Description](https://github.com/SENG-350-2024-fall/Team7/wiki/Milestone-3:-Design-Diagrams-and-System-Description) and [Milestone 4: Design Diagrams Changes](https://github.com/SENG-350-2024-fall/Team7/wiki/Milestone-4:-Design-Diagrams-Changes). We also deviated from our original plan of having a full SQL database and ended up implementing a JSON database instead.