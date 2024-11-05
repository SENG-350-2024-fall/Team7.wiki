# Design Patterns
The MisterEd system is a new software with no previous code to work on, yet it faces many common challenges that have been encountered by past programmers.  These common challenges have pre-determined "best practices" for handling them called "Design Patterns" that have aleady been tested and proven reliable.  For this milestone we have identified 5 aspects of our systems where design patterns would be useful to help us meet requirements.

The design patterns used and their implementation details are outlined in the following sections.

## Observer Pattern

The Observer Pattern is a design pattern in which a subject mantains a list of its "observers", and notifies the observers whenever a state changes in the service.  It solves the problem of notifying an open ended amount of interested parties of an update to the subjects state without making them tightly coupled.

We implemented the Observer design pattern in our system in the context of the patient “observing” their location in the emergency department’s waitlist.  This will allow the ability to update a hospitals waitlist information for all user's who are currently "observing" the hospitals waitlist.

 It’s implementation is in [WaitlistStore.jsx](https://github.com/SENG-350-2024-fall/Team7/blob/main/mr_ed/src/services/WaitlistStore.jsx), it is used by [mrEdHeader.jsx](https://github.com/SENG-350-2024-fall/Team7/blob/main/mr_ed/src/components/mrEdHeader.jsx) and [BrowseEDs.jsx](https://github.com/SENG-350-2024-fall/Team7/blob/main/mr_ed/src/components/BrowseEDs.jsx).  The key functionality is the ability to Subscribe, Unsubscribe (via the return value of Subscribe), and notifyListeners.  This makes it so that the [mrEdHeader.jsx](https://github.com/SENG-350-2024-fall/Team7/blob/main/mr_ed/src/components/mrEdHeader.jsx) component is able to "Subscribe" to the waitlist position updates so that they receive updates whenever the value changes.  This will allow the patient to observe their current waitlist position by looking at the "Waitlist Position" value in the header.


## Decorator pattern 
The Decorator Pattern is a structural design pattern that allows behavior to be added to individual objects, dynamically, without affecting the behavior of other objects from the same class. This pattern involves a set of decorator classes that are used to wrap components. Decorators provide a flexible alternative to subclassing for extending functionality. In essence, the pattern enhances or modifies object behavior at runtime rather than at compile-time, promoting the open/closed principle where classes are open for extension but closed for modification.

In the context of our Mr Ed system, the Decorator Pattern has been used to extend the User class. The base class encapsulates common properties like Username, Password, Name, Email, PhoneNumber, and UserRole. By utilizing decorators, specific user types such as Patient, Admin, MedicalStaff, and Caller, are created each inheriting from the User class and introducing their unique properties and methods. For instance, the Patient decorator adds attributes like HealthNumber, Gender, Address, and Birthdate, and overrides User class methods to include these additional properties in the results.


## Singleton Pattern
The Singleton pattern is a design pattern that ensures a class has only one instance and provides a global access point. This is useful in scenarios where a single object is needed across an application, such as a database connection to prevent resource conflicts and manage shared data efficiently.

The Mister Ed system uses the Singleton pattern for database implementation to ensure a single connection instance is shared across the application. This design prevents multiple connections from being created, conserving resources and reducing potential conflicts. By centralizing database access, Mister Ed handles data efficiently and reliably. This is crucial for real-time access to patient and waitlist information with a high website load. This database connection is made in the [AuthContext.jsx](https://github.com/SENG-350-2024-fall/Team7/blob/main/mr_ed/src/utils/AuthContext.jsx) file and used across many other code files.


## State Pattern
The State Pattern is a behavioural design pattern that allows an object to act similarly to a finite state machine: the object changes its behaviour according to internal state changes. This pattern involves a set of state classes that each implement a state interface and override each of the methods according to the desired behaviour of the particular state. Crucially, every class has its own method override that changes the current state, and each state is accessible from at least one other state. This improves the maintainability of the code by facilitating the addition of (possibly many) new states. 

We implemented this pattern in the context of Medical Staff having different "states" when reviewing patient triage results: Assigned and Unassigned. In the `UnassignedSate`, the user cannot view patient medical information or provide a recommendation to the patient, while the `AssignedState` allows them to enjoy both of these functionalities. Its implementation can be found in the [TriageReview.jsx](https://github.com/SENG-350-2024-fall/Team7/blob/main/mr_ed/src/components/TriageReview.jsx) component. This design pattern will facilitate the addition of new states in the event of changing requirements. 

It should be noted that the current implementation does not include a state interface, as interfaces are not usable in JSX. The solution is to modify this file to be TSX, but we have left that to a future milestone.

## Template Pattern
The Template Pattern was applied to your code to create a flexible, reusable structure for the triage survey process. By implementing a base TriageSurvey component, we established a general template for gathering and displaying patient symptoms and triage information. This base component includes common functionality, like form handling and submission logic, while allowing specific surveys (e.g., VirtualTriageSurvey) to define custom questions and configurations. This approach enables the Mister Ed system to easily accommodate different types of surveys with unique requirements while maintaining a consistent structure, improving code maintainability and scalability.
