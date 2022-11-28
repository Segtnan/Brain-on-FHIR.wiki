This class is our extension of the QuestionnaireResponse resource type in FHIR. We've added 7 additional fields. These are:

- UUID
- Group
- GroupID
- DiseaseStatus
- DateOfTest
- DateOfAnswer
- Location

These are the additional information we need for our usecase. Getters and setters have also been created for all 7 variables. We've decided to utilize the FHIR format for encoding the actual responses to our questionnaires.