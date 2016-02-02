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

The following fields exist on Group and would be helpful for representing huddles:

| Field              | Card | Value / Description |
| ------------------ | ---- | ------------------- |
| type               | 1..1 | `person` |
| actual             | 1..1 | `true` |
| code               | 0..1 | _make up our own code to represent huddle lists_ |
| name               | 0..1 | _friendly name, e.g., Hennawi Huddle Feb 2, 2016_ |
| quantity           | 0..1 | _count of patients (optional, but may helpful for UI?)_ |
| member             | 0..* | _represents each member in the list_ |
| member -> entity   | 1..1 | _reference to patient_ |
| member -> period   | 0..1 | _could potentially use to indicate huddle date (a little creative)_ |
| member -> inactive | 0..1 | _could potentially use as flag to indicate the patient has been discussed (also creative)_ |

# List

According to the FHIR definition,
> The List resource is a flat, possibly ordered, collection of records. List resources are used in many places, including allergies, medications, alerts, family history, medical history, etc. List resources can be used to support patient-specific clinical lists as well as lists that manage workflows such as tracking patients, managing teaching cases, etc.

The following fields exist on List and would be helpful for representing huddles:

| Field              | Card | Value / Description |
| ------------------ | ---- | ------------------- |
| title | 0..1 | _friendly name, e.g., Hennawi Huddle Feb 2, 2016_ |
| code               | 0..1 | _make up our own code to represent huddle lists_ |
| source | 0..1 | _either IE (as a device) or the practitioner leading the huddle_ |
| status | 1..1 | `current` _if today or in the future,_ `retired` _if in the past_ |
| date | 0..1 | _technically the date the list was prepared, but perhaps could be huddle date?_ |
| mode | 1..1 | `working` _if today or in the future,_ `snapshot` _if in the past?_ |
| entry             | 0..* | _represents each member in the list_ |
| entry -> flag | 0..1 | _a code indicating why the patient was added to the list_ |
| entry -> deleted | 0..1 | _could potentially use as flag to indicate the patient has been discussed, but that might be too far from real intent.  Also would require list mode to be_ `changes`. |
| entry -> item   | 1..1 | _reference to patient_ |
