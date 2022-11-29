The internally used data format is the SEGTNAN model. This model contains the response to a questionnaire. In order to make the SEGTNAN model FHIR compliant, we've decided to extend the FHIR resource type QuestionnaireResponse. This extended version is what we call the SegtnanQuestionnaireResponse. We've added 7 additional fields. These are:

- UUID
- Group
- GroupID
- DiseaseStatus
- DateOfTest
- DateOfAnswer
- Location

These are the additional information we need for our usecase. Getters and setters have also been created for all 7 variables. We've decided to utilize the FHIR format for encoding the actual responses to our questionnaires.