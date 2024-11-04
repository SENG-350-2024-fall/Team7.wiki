The following sections describe the changes we made to the existing Mister Ed System Description and UML Diagrams. Each section explains why we did or did not make changes for this milestone, and, if we did make changes, describes how that section was changed.

# System Description


# UML Diagrams


## Activity Model - Lachlan


## Class Model - Paisley
The class model was updated for this iteration as during system implementation we discovered there were important class attributes that were required in the system code but not documented in the class model. The changes required where additional attributes in the Patient and Triage classes. We realized that the Mr Ed system and Medical Staff would require more information about patients than what was provided currently to make accurate assesments on whether the patient should go to the hospital. The additional attributes added to Patient were PriorMedicalConditions, Allergies, and CurrentMedications. The additional attributes added to Triage were SymptomType, SymptomAffectedArea, and SymptomDuration, while the more general Symptoms attribute was removed.

## Collaboration Model - Tristan


## Component Model - Tristan


## Data Flow Model - Tay + Lachlan


## Deployment Model - Luca


## Entity Relationship Model - Paisley


## Sequence Model - Luca


## State Machine Model - Tay

