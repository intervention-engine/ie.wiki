# Overview

Intervention Engine will need to support the notion of a huddle list.  A huddle list is a list of people who should be discussed during a specific huddle.  The following are the features required by huddle lists:
* **Huddle Date**: This is the date on which the huddle should take place
* **Huddle Leader**: A reference to the practitioner, organization, or group leading the huddle.  This is to support multiple care teams.
* **Huddle Patient Roster**: The list of patients to be discussed.
* **Huddle Patient Reason**: For each patient in the roster, the reason the patient was added.  Probably a code, but could be text.
* **Huddle Patient Status**: For each patient in the roster, a flag indicating if the patient was actually discussed during this huddle.

In the future, each patient entry might also contain a reference to the interventions that were decided upon during the huddle, but this is not an initial requirement.

# Approaches

It appears that there are two potential resources that could be used: [Group](http://hl7.org/fhir/DSTU2/group.html) and [List](http://hl7.org/fhir/DSTU2/list.html).  Neither is perfect, however; both would require extensions.

# Group

According to the FHIR definition, Group
> Represents a defined collection of entities that may be discussed or acted upon collectively but which are not expected to act collectively and are not formally or legally recognized; i.e. a collection of entities that isn't an Organization.

# List

According to the FHIR definition,
> The List resource is a flat, possibly ordered, collection of records. List resources are used in many places, including allergies, medications, alerts, family history, medical history, etc. List resources can be used to support patient-specific clinical lists as well as lists that manage workflows such as tracking patients, managing teaching cases, etc. 