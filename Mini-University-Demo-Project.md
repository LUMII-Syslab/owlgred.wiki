This repository contains the Mini University demo ontology used to illustrate the updated web-based OWLGrEd visual notation and tooling for OWL 2 ontology management.

## Graphical OWL ontology (Mini University)
The Mini University ontology is represented using a UML-inspired graphical notation for OWL 2.
<img alt="Screenshot 2026-03-02 084836" src="https://github.com/user-attachments/assets/9f677281-94dc-42ec-8840-5dd348cd4db4" />

## OWL export in Turtle

## Graphical example of property qualifiers
Contextual metadata attached to a property axiom or property assertion, such as temporal validity, provenance, or confidence.
* qualifiers are encoded using OWL 2 annotation properties,
* the qualifier-to-property link is represented via an AnnotationAssertion that connects the qualifier annotation property to the qualified property,
* additional nested annotations can further describe the qualifier (for example expected value type via rdfs:range or multiplicity constraints),
* once defined, the same qualifier annotation properties can be reused to annotate instance-level assertions.
<img alt="Screenshot 2026-03-02 085842" src="https://github.com/user-attachments/assets/fe0fb20d-d2de-4e28-9716-6c74719dbcb8" />
