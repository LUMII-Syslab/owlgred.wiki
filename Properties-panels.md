# Class Property Panel:
## Main Tab

The Main tab of the Class property panel is used to edit the main information about a class and its basic OWL axioms.

It contains the class name, the main comment field, and sections for class expressions and annotations.

<img width="400" height="670" alt="ClassMain" src="https://github.com/user-attachments/assets/970a7ffb-4694-4edf-ab50-bc295da9162a" />

### Name
The Name field contains the class name. This is the main identifier of the class in the ontology.

Example: `Student`

### Comment

The Comment field represents the first class annotation assertion of type rdfs:comment.

It is used to store a human-readable description of the class.
In OWL terms, this corresponds to an AnnotationAssertion axiom whose annotation property is rdfs:comment.

Example:
MandatoryCourse has the comment:
`"Mandatory courses are taught by only professors"`
<img width="900" alt="ClassComment" src="https://github.com/user-attachments/assets/760dd5b4-b99d-49f3-9e74-465abf5729af" />

This corresponds to: `AnnotationAssertion(rdfs:comment :MandatoryCourse "Mandatory courses are taught by only professors")`

**Each section below contains OWL axioms related to the selected class.**
**A new entry can be added by pressing the `+` button.**

### EquivalentClasses

This section contains class expressions that are equivalent to the selected class.

Example:
Professor is equivalent to:
`Teacher and facultyLevel value Level_Professor`
<img width="900" alt="ClassEquivalent" src="https://github.com/user-attachments/assets/e4d2cbe3-2371-4229-8718-f96b594c44c7" />

This means that a class member is a Professor exactly when it is a Teacher whose facultyLevel is Level_Professor.

### SuperClasses

This section contains superclass axioms of the selected class.
<img width="900" alt="classSuperclass" src="https://github.com/user-attachments/assets/5890b5e0-26d2-42d9-924a-01bbffa0aa91" />

Example:
Student has superclass:
`:Person`

It also has superclass restrictions:

exactly 1 enrolled value from AcademicProgram
at least one takes value from Course

So, in OWLGrEd, the SuperClasses section for Student would include:

`Person`

`enrolled exactly 1 AcademicProgram`

`takes some Course`

### DisjointClasses

This section contains classes that are disjoint with the selected class.
<img width="900" alt="classDisjoint" src="https://github.com/user-attachments/assets/fb975c7f-203a-4fbe-9dd3-4c89e2106387" />

Example:

`MandatoryCourse is disjoint with OptionalCourse`

This means that no individual can belong to both classes at the same time.

### Keys

The Keys section is used to define **HasKey** axioms for the selected class.

A key specifies one or more properties that can be used to uniquely identify individuals of that class. In OWL, this corresponds to a HasKey axiom.
<img width="839" height="153" alt="classKey" src="https://github.com/user-attachments/assets/649cb79a-e3cc-4025-82ac-6873c2b3fe13" />

Example:

Person has key: `personID`

This corresponds to: `HasKey(foaf:Person ( :personID ))`

**Keys dialog**

The Keys dialog contains a table where each row represents one property included in the key.
<img width="771" height="400" alt="classKeyDialog" src="https://github.com/user-attachments/assets/6ed2a957-b1f5-41c5-a446-a722b3d5f5fc" />

It has the following columns:

* Property - the property used as part of the key
* IsInverse - specifies whether the inverse of the property is used
* Delete - removes the property from the key definition

The `Add` button inserts a new row, allowing another property to be included in the same key.

The dialog therefore allows a key to consist of one or several properties.

### Annotation

This section contains other annotations of the class.

These are annotation assertions attached to the class, such as labels, comments, notes, or other metadata.

Each annotation corresponds to an AnnotationAssertion axiom whose subject is the selected class.

Example:

`annotation type: comment`

`value: Mandatory courses are taught by only professors`

`language: en`

This corresponds to an annotation assertion such as:

`AnnotationAssertion(rdfs:comment :MandatoryCourse "Mandatory courses are taught by only professors"@en)`

To create or edit an annotation, click the `+` button in the Annotation section. This opens the Annotation dialog.

**Annotation dialog**

<img width="691" height="495" alt="classAnnotationDialog" src="https://github.com/user-attachments/assets/058a03ea-bee5-4f42-bce5-333dd7260c1a" />

The Annotation dialog contains the following fields:

* AnnotationType - the annotation property used for the annotation
* Value - the annotation value
* Language - the language tag of the annotation value