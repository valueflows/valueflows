# Specification Overview

## Goals and compromises

*This section is non-normative.*

We have tried to make this vocabulary as technology-agnostic as possible, as it represents a domain ontology for economic activity that we believe can be useful well into the future.  We know from the past that technology moves relatively quickly.  This includes technical protocols and formats for interoperability, and also bleeds into data modeling techniques, no matter how much we in the industry try to create universal modeling methods.  We have tried to balance full use case support with simplicity and clarity in various protocols, with some compromises made along the way.  We represent the vocabulary in various ways, and plan to add formats and protocols as new needs arise.

## Source specification

*This section is normative.*

* The "system of record" (authoritative data source) is this **[linked open data turtle (ttl) file](../assets/all_vf.TTL){target="_blank"}**.

* The preferred namespace prefix is "vf".  The linked open data namespace base URI is `https://w3id.org/valueflows/ont/vf#`, supporting the following formats.

    * https://w3id.org/valueflows/ont/vf.ttl
    * https://w3id.org/valueflows/ont/vf.html
    * https://w3id.org/valueflows/ont/vf.xml
    * https://w3id.org/valueflows/ont/vf.rdf
    * https://w3id.org/valueflows/ont/vf.owl
    * https://w3id.org/valueflows/ont/vf.nt
    * https://w3id.org/valueflows/ont/vf.trig
    * https://w3id.org/valueflows/ont/vf.n3

* A more readable **[formatted text version of the vocabulary](all_vf.md)** is included.  This version intentionally                         does not include the named individuals, domain unions, and other rdf constructs that are found in the turtle file but do not contribute to understanding of the classes and properties of the ontology itself.

## Visualization of the specification

*This section is non-normative.*

* A **[class and property diagram of the ontology](uml.md)** is included for a visual representation, along with some explanation of compromises made between rdf-based / json-based / relational / object oriented methods.

* For easier visualization along with textual explanation of subject area parts of the model, a **[diagram explanation page](model-text.md)** is also included.

## Other formats

*This section is non-normative.*

These formats are correct as far as we know, but are generated and not thoroughly validated at this time.

* A **[LinkML file](valueflows.yaml){target="_blank"}** is generated with [this custom translator](https://codeberg.org/valueflows/vf-linkml) from the turtle file, and is used to generate the following.

* A generated **[json-ld context file](all_vf_context.jsonld){target="_blank"}** is included.  It reflects the complete turtle file.

* A generated **[json-schema](all_vf.json){target="_blank"}** version is included.  It reflects the complete turtle file.
