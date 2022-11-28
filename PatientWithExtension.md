PatientWithExtension is a simple class we made to showcase how to extend a FHIR resource type. The class extends the Patient class/resource type, and adds one additional field `MyExtensionValue`.
This is simply done with the following code block:
```java
@Child(name = "MyExtensionValue")
@Extension(url="http://acme.org/#MyExtensionValue", definedLocally = true, isModifier = false)
private StringType myExtensionValue;
```
Hapi FHIR comes with all the resource types specified in FHIR, however when changing those, we need to let Hapi FHIR know. This is done simply by extending the class for the specified resource type, e.g. Patient, and annotating the new class with an `@ResourceDef(name=Patient)`, for the Patient resource type.

We've also created getters and setters for the additional field.


```java
@ResourceDef(name="Patient")
public class PatientWithExtension extends Patient {

    @Child(name = "MyExtensionValue")
    @Extension(url="http://acme.org/#MyExtensionValue", definedLocally = true, isModifier = false)
    private StringType myExtensionValue;


    public StringType getMyExtensionValue() {
        return myExtensionValue;
    }

    public PatientWithExtension setMyExtensionValue(StringType myExtensionValue) {
        this.myExtensionValue = myExtensionValue;
        return this;
    }
}
```