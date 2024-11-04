# Design Patterns

## Decorator pattern 
The Decorator Pattern is a structural design pattern that allows behavior to be added to individual objects, dynamically, without affecting the behavior of other objects from the same class. This pattern involves a set of decorator classes that are used to wrap components. Decorators provide a flexible alternative to subclassing for extending functionality. In essence, the pattern enhances or modifies object behavior at runtime rather than at compile-time, promoting the open/closed principle where classes are open for extension but closed for modification.

In the context of our Mr Ed system, the Decorator Pattern has been used to extend the User class. The base class encapsulates common properties like Username, Password, Name, Email, PhoneNumber, and UserRole. By utilizing decorators, specific user types such as Patient, Admin, MedicalStaff, and Caller, are created each inheriting from the User class and introducing their unique properties and methods. For instance, the Patient decorator adds attributes like HealthNumber, Gender, Address, and Birthdate, and overrides User class methods to include these additional properties in the results.

