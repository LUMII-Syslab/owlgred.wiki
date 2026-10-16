# Ontologies
An ontology is a set of precise descriptive statements about some part of the world (usually referred to as the domain of interest or the subject matter of the ontology). Precise descriptions satisfy several purposes: most notably, they prevent misunderstandings in human communication and they ensure that software behaves in a uniform, predictable way and works well with other software.
What is OWL 2 [OWL 2 Primer](http://www.w3.org/TR/owl2-primer/#CWhat_is_OWL_2.3F)

## Ontology Seed Diagram

<img alt="Screenshot 2026-04-30 112625" src="https://github.com/user-attachments/assets/c982d4af-784c-43ad-8fd9-265321b95e3e" />

### New Diagram 
On the "Diagrams" screen, click the "New Diagram" button and the "New Diagram" form will appear.

### Existing Diagram
Select the ontology seed diagram from the list.

**Select an element from the left toolbar and edit its details in the right properties panel.**

# Namespaces declaration
Namespaces are used to declare prefixes for IRIs used in the ontology. This allows shorter and more readable names to be used in diagrams and property panels.

<img width="100%" alt="Namespaces" src="https://github.com/user-attachments/assets/b83495f4-987a-4c17-927f-29e388e76efd" />


# Classes
In OWLGrEd notation, classes are represented by yellow nodes with the name of the class at the top. The class node may also contain attributes, restrictions, or other text notations related to the class. See also the [Class Properties Panel](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#class-properties-panel).

<img width="50%" alt="class" src="https://github.com/user-attachments/assets/2bb8dc24-a19a-4063-9f1e-90856fe260da" />

# Class Hierarchies
## Subclass Of – generalization notation
This notation shows that one class is a subclass of another class. It corresponds to the OWL axiom `SubClassOf`. 

<img width="50%" alt="generalization" src="https://github.com/user-attachments/assets/f42f2ca1-c946-44d6-a3fb-134b112246ee" />

## Subclass Of – horizontal fork notation
This notation shows that several classes are subclasses of the same superclass using a shared fork. 

<img width="50%" alt="generalizationFork" src="https://github.com/user-attachments/assets/dcf300c0-dbb5-4ab3-87e3-71a16d1bae57" />

## Subclass Of – text notation
This notation shows superclass expressions in text form inside the class node or in the class property panel. See [SuperClasses](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#superclasses).

<img width="40%" alt="supersclasses" src="https://github.com/user-attachments/assets/25b18d14-2dd4-49a0-87fa-2d212e14bfa9" />

# Equivalent Classes
Equivalent classes express that two or more class descriptions define exactly the same set of individuals. 

## Equivalent Classes - Line Notation
This notation represents an equivalence relation between classes using a line.

<img width="50%" alt="equivalent1" src="https://github.com/user-attachments/assets/44908f5a-e812-49a3-be13-2f5ba9cb810f" />

## Equivalent Classes - Node Notation
This notation represents class equivalence using a separate node connected to the participating classes.

<img width="50%" alt="equivalent2" src="https://github.com/user-attachments/assets/4c56a9f5-468b-411f-8cde-81ac52dbb39f" />

## Equivalent Classes - Text Notation
This notation represents equivalent class expressions as text. See [EquivalentClasses](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#equivalentclasses).

<img width="60%" alt="equivalent3" src="https://github.com/user-attachments/assets/e695deaa-c17d-408f-9b2a-17c008845e62" />

# Disjoint Classes
Disjoint classes express that the same individual cannot belong to both classes at the same time.

## Disjoint Classes - Line Notation
This notation represents disjointness between classes using a line.

<img width="50%" alt="disjoint1" src="https://github.com/user-attachments/assets/58502a7b-ba6c-4bc3-a607-ef68b39e79bf" />

## Disjoint Classes - Node Notation
This notation represents class disjointness using a separate node connected to the participating classes.

<img width="50%" alt="disjoint2" src="https://github.com/user-attachments/assets/b52af61b-0bc8-4296-899e-4e0e825158ad" />

## Disjoint Classes - Text Notation
This notation represents disjoint class expressions as text. See [DisjointClasses](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#disjointclasses).

<img width="60%" alt="disjoint3" src="https://github.com/user-attachments/assets/50f325d1-b4f8-4906-ad4d-f8ed163b4d97" />

# Has Key
This notation represents a `HasKey` axiom for a class. A key specifies one or more properties that can be used to identify individuals of that class. Keys can be managed in [Keys](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#keys).

<img width="30%" alt="HasKey" src="https://github.com/user-attachments/assets/40fffda4-84ef-4d8a-b821-b97b5cc7e170" />

# Individuals
In OWLGrEd notation, individuals are represented by purple nodes. Individual nodes represent named instances of classes.

<img width="50%" alt="Instance" src="https://github.com/user-attachments/assets/487cc7d2-ab59-4bd0-96c9-06a5eea47b4c" />

## Instance Of
The instance of relation links an individual to its class.

### Instance Of – line notation
This notation shows that an individual is an instance of a class.

<img width="50%" alt="InstanceOf" src="https://github.com/user-attachments/assets/fce37190-39d3-4952-9705-92e3e0a33bdb" />

### Instance Of – text notation
This notation shows the class membership of an individual in text form.

<img width="30%" alt="InstanceOf2" src="https://github.com/user-attachments/assets/be5c48ad-1a21-4154-bbd3-93ad962e25ea" />

## Same individuals
Same individuals express that two or more names refer to the same individual.

### Same individuals - line notation
This notation represents equality between individuals using a line.

<img width="50%" alt="sameAs1" src="https://github.com/user-attachments/assets/6997224f-006a-4e17-b4f4-101342602806" />

### Same individuals - node notation
This notation represents equality between individuals using a separate node.

<img width="50%" alt="sameAs2" src="https://github.com/user-attachments/assets/02efc76c-ff1e-4f7b-8f92-a398a0604849" />

### Same individuals - text notation
This notation represents the same individual relation in text form.

<img width="50%" alt="sameAs3" src="https://github.com/user-attachments/assets/87ad39b4-8ad1-40cf-8486-d75f9be52f08" />


## Different individuals
Different individuals express that two or more individuals are distinct.

### Different individuals - line notation
This notation represents inequality between individuals using a line.

<img width="50%" alt="different1" src="https://github.com/user-attachments/assets/99926588-0fc6-4731-a251-e976bc5b10b0" />

### Different individuals - node notation
This notation represents inequality between individuals using a separate node.

<img width="50%" alt="different2" src="https://github.com/user-attachments/assets/75562a2b-24c1-488c-af62-d74706d40b70" />

### Different individuals - text notation
This notation represents different individuals in text form.

<img width="50%" alt="different3" src="https://github.com/user-attachments/assets/2adee11c-b133-4196-9a0a-50aa7b174f17" />

### Individual list inside a class node

Individuals can be displayed as a compact list inside a class node instead of using a separate node for each individual.

Each individual is shown by its identifier and can also have a label taken from a selected property, for example, `Bob (P001)`. Other property values remain available for editing but are not shown in the diagram.

The optional `OneOf` marker indicates that the class consists exactly of the listed individuals.

<img width="40%" alt="InstanceListClass" src="https://github.com/user-attachments/assets/5dc029a2-21f5-4903-87f4-0cd871e13c3f" />

### Dedicated individual list node

Individuals can also be displayed in a separate list node. This node contains individuals of a particular class and can show selected property values in a table-like format.

For example, a list of organizations can show their identifiers together with `organizationCode` and `memberCount` values.

The optional `OneOf` marker can also be used here.

For both types of lists, the number of displayed individuals can be limited. Individuals not shown in the diagram remain in the ontology and are available for editing and export.

<img alt="InstanceList" src="https://github.com/user-attachments/assets/81a49202-f4c8-4551-b6c7-fa77431a4faa" />


### Managing individuals

The **Manage Individual list** dialog allows users to add, edit and remove individuals from the list.

<img alt="InstanceListForm" src="https://github.com/user-attachments/assets/44df5151-578a-44eb-b2c8-6204773a3c39" />

- **Only these declared individuals belong to the class (owl:oneOf)** – when selected, the class is defined as containing exactly the listed individuals.
- **Visible individual count in the element node** – sets the maximum number of individuals displayed in the diagram. Other individuals remain in the ontology.
- **Individual table** – contains an **IRI** column and a column for each data and object property specified for the class. Individual IRIs and property values can be edited directly in the table.


# Object Properties
Object properties describe relations between individuals of classes.

## Object Property Association notation
This notation represents an object property as an association between two classes. One line combines the property and its inverse property. These properties can be edited in [Association Properties Panel](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#association-properties-panel).

<img width="50%" alt="Association" src="https://github.com/user-attachments/assets/c7284c1e-0b10-4b8e-b9f9-2bfc0f5b8cf3" />

## Object Property - Node notation
This notation represents an object property using a separate node connected to its domain and range classes.

<img width="50%" alt="AssociationNode" src="https://github.com/user-attachments/assets/f4cf70b5-bc94-4f57-9d4c-c884d7e92b06" />

## Object Property Assertion - line notation
This notation represents an object property assertion between two individuals using a line.

<img width="50%" alt="objectPropertyAssertion" src="https://github.com/user-attachments/assets/ee45e8cb-eb81-46f1-884c-582d5337a7b6" />

## Object Property Assertion - Node notation
This notation represents an object property assertion using a separate node.

<img width="50%" alt="objectPropertyAssertionNode" src="https://github.com/user-attachments/assets/17c10bbc-cb67-4296-80cc-92986d0423f4" />

# Data Properties
Data properties describe relations between individuals and literal values.

## Data Properties - text notation
This notation represents a data property as text, usually inside a class node. These properties can be edited in [Attributes Tab](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#attributes-tab).

<img width="50%" alt="dataProperty" src="https://github.com/user-attachments/assets/12090e73-e633-48d2-87f3-3334003177b9" />

## Data Property - node notation
This notation represents a data property using a separate node connected to a class and a datatype. 
<img width="50%" alt="dataPropertyNode" src="https://github.com/user-attachments/assets/391ccb4c-4aea-46a4-9206-55fd6b75a523" />


## Data Property Assertion - text notation
This notation represents a data property assertion between an individual and a literal value in text form.

<img width="50%" alt="dataPropertyAssertion" src="https://github.com/user-attachments/assets/04c25b92-993d-425a-9e9e-774262820611" />

## Data Property Assertion - node notation
This notation represents a data property assertion using a separate node.

<img width="50%" alt="dataPropertyAssertionNode" src="https://github.com/user-attachments/assets/4b79ee6c-9bb2-4300-b81c-d37c56a0c64e" />


# Datatypes
Datatypes represent the types of literal values, such as `string`, `integer`, or restricted datatype expressions. Datatype values used in attributes can be specified in [Attribute Dialog](https://github.com/LUMII-Syslab/owlgred/wiki/Properties-panels#type).

<img width="50%" alt="dataType" src="https://github.com/user-attachments/assets/0073b6e3-be57-4bc2-ac7a-794c8422af5d" />

# Property Restrictions
Property restrictions represent class expressions based on property constraints, such as existential restrictions, universal restrictions, and cardinality restrictions.

<img width="50%" alt="restriction" src="https://github.com/user-attachments/assets/0b3e2008-8b63-4efe-9596-a6991e7015c8" />

# Annotations
Annotations provide descriptive information and metadata for ontology elements. They do not affect logical reasoning.

## Annotation - node notation
This notation represents an annotation using a separate node.

<img width="100%" alt="Annotation1" src="https://github.com/user-attachments/assets/5e32129a-d419-448a-9772-78eabb873580" />

## Annotation - text notation
This notation represents an annotation in text form.

<img width="70%" alt="annotation2" src="https://github.com/user-attachments/assets/eece9627-b8a0-4842-97de-9d27eb926415" />

## Classifiers

<img alt="classif" src="https://github.com/user-attachments/assets/553c67f5-f765-40d3-a0d0-cd5c4ca4f909" />

Classifiers are used to represent controlled sets of values, such as gender, status, topic or role. OWLGrEd uses a common graphical element for different types of classifiers.

The classifier type determines how its values are represented in OWL or SKOS.

### Datatype classifier

A datatype classifier contains a fixed set of literal values, such as `Male` and `Female`. It is represented in OWL as a datatype enumeration (`DataOneOf`).

### OWL individual classifier

An OWL individual classifier contains a fixed set of named individuals, such as `Active`, `Inactive` and `Archived`.

The classifier is represented as an OWL class defined by these distinct individuals (`ObjectOneOf`).

### SKOS vocabulary classifier

A SKOS vocabulary classifier represents a set of concepts, such as `SemanticWeb`, `ArtificialIntelligence` and `Databases`.

The classifier is represented as a `skos:ConceptScheme`, with its values represented as `skos:Concept` instances linked to the scheme.

### Classifier vocabulary

A classifier vocabulary combines OWL individual and SKOS vocabulary representations.

For example, `CommunityRole` can contain the values `Member`, `Moderator` and `Administrator`. These values can be used as OWL individuals and also represented as SKOS concepts.