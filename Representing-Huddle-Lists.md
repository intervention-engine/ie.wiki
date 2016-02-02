# Overview

Intervention Engine will need to support the notion of a huddle list.  A huddle list is a list of people who should be discussed during a specific huddle.  The following are the features required by huddle lists:
* **Huddle Date**: This is the date on which the huddle should take place
* **Huddle Leader**: A reference to the practitioner, organization, or group leading the huddle.  This is to support multiple care teams.
* **Huddle Patient Roster**: The list of patients to be discussed.
* **Huddle Patient Reason**: For each patient in the roster, the reason the patient was added.  Probably a code, but could be text.
* **Huddle Patient Review Date**: For each patient in the roster, when the patient was actually discussed for this huddle.

In the future, each patient entry might also contain a reference to the interventions that were decided upon during the huddle, but this is not an initial requirement.

# Approaches

It appears that there are two potential resources that could be used: [Group](http://hl7.org/fhir/DSTU2/group.html) and [List](http://hl7.org/fhir/DSTU2/list.html).  Neither is perfect, however; both would require extensions.  A third approach would be to create our own `Huddle` resource, but that would limit our interoperability with other FHIR servers.  That said, even the `Group` and `List` approaches likely require extensions, so our interoperability is already somewhat hindered.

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
| member.entity      | 1..1 | _reference to patient_ |
| member.period      | 0..1 | _could potentially use to indicate huddle date (a little creative)_ |
| member.inactive    | 0..1 | _could potentially use as flag to indicate the patient has been discussed (also creative)_ |

This doesn't cover the following requirements: huddle leader, huddle patient reason.  For these, we would need to introduce the following extensions:

| Extends      | Field  | Card | Type                                             | Value / Description |
| ------------ | ------ | ---- | ------------------------------------------------ | ------------------- |
| Group        | leader | 0..1 | Reference(Group \| Practitioner \| Organization) | _the group leader_ |
| Group.member | reason | 0..1 | CodeableConcept                                  | _the reason the entity is a member of the group_ |

We should also consider _not_ using `member.period` for the huddle date or `member.inactive` for the review flag.  In this case, we should add the following extensions as well:

| Extends      | Field     | Card | Type               | Value / Description |
| ------------ | --------- | ---- | ------------------ | ------------------- |
| Group        | active[x] | 0..1 | dateTime \| period | _the date or period the group is active_ |
| Group.member | reviewed  | 0..1 | dateTime           | _when the group member was reviewed_ |

_NOTE: Non-huddle-specific field names were used to encourage flexibility and potential re-use._

# List

According to the FHIR definition,
> The List resource is a flat, possibly ordered, collection of records. List resources are used in many places, including allergies, medications, alerts, family history, medical history, etc. List resources can be used to support patient-specific clinical lists as well as lists that manage workflows such as tracking patients, managing teaching cases, etc.

The following fields exist on List and would be helpful for representing huddles:

| Field         | Card | Value / Description |
| ------------- | ---- | ------------------- |
| title         | 0..1 | _friendly name, e.g., Hennawi Huddle Feb 2, 2016_ |
| code          | 0..1 | _make up our own code to represent huddle lists_ |
| source        | 0..1 | _either IE (as a device) or the practitioner leading the huddle_ |
| status        | 1..1 | `current` _if today or in the future,_ `retired` _if in the past_ |
| date          | 0..1 | _technically the date the list was prepared, but perhaps could be huddle date?_ |
| mode          | 1..1 | `working` _if today or in the future,_ `snapshot` _if in the past -- but `changes` if we choose to use entry.flag or entry.deleted_ |
| entry         | 0..* | _represents each member in the list_ |
| entry.flag    | 0..1 | _a code indicating why the patient was added to the list (requires mode: `changes`)_ |
| entry.deleted | 0..1 | _could potentially use as flag to indicate the patient has been discussed (requires mode: `changes`)_ |
| entry.date    | 1..1 | _when the patient was added to the list_ |
| entry.item    | 1..1 | _reference to patient_ |

If we take a liberal interpretation of all of the property definitions in list, it covers the major requirements (although the _source_ cannot be a Group or Organization).  If we take a more conservative approach, we should consider one or all of the following extensions (but beware that some are _very_ close to existing list properties):

| Extends    | Field     | Card | Type                                             | Value / Description |
| -----------| --------- | ---- | ------------------------------------------------ | ------------------- |
| List       | active[x] | 0..1 | dateTime \| period                               | _the date or period the list is active_ |
| List       | steward   | 0..1 | Reference(Group \| Practitioner \| Organization) | _the steward responsible for the list_ |
| List.entry | reason    | 0..1 | CodeableConcept                                  | _the reason the entity is in the list_ |
| List.entry | reviewed  | 0..1 | dateTime                                         | _when the list member was reviewed_ |

_NOTE: Non-huddle-specific field names were used to encourage flexibility and potential re-use._

# Huddle

Creating our own `Huddle` resource would give us the most flexibility, as we could design it specific to our needs.  That said, it does hinder interoperability with other FHIR servers -- either they would need to support our custom resource, or we would need to maintain a separate data store just for huddle data (all other data could still reside in a 3rd party FHIR server).

A custom Huddle resource might look something like this:

| Field          | Card | Type                                             | Value / Description |
| -------------- | ---- | ------------------------------------------------ | ------------------- |
| name           | 0..1 | string                                           | _friendly name, e.g., Hennawi Huddle Feb 2, 2016_ |
| team           | 0..1 | Reference(Group \| Practitioner \| Organization) | _the team participating in the huddle_ |
| scheduled[x]   | 0..1 | dateTime \| period                               | _the date or period the huddle is scheduled for_   |
| status         | 1..1 | code                                             | `planned` \| `in progress` \| `completed` \| `canceled` |
| topic          | 0..* |                                                  | _a topic to discuss, currently always a patient_ |
| topic.subject  | 1..1 | Reference(Patient)                               | _the patient to discuss_ |
| topic.reason   | 0..1 | CodeableConcept                                  | _the reason the topic  is in the huddle list_ |
| topic.source   | 0..1 | Reference(Practitioner | Device)                 | _who added the topic to the list |
| topic.added    | 0..1 | dateTime                                         | _when the topic was added to the list |
| topic.reviewed | 0..1 | dateTime                                         | _flag to indicate when the topic was reviewed_ |