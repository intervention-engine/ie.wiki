Requirements
============

*NOTE: As discussed [elsewhere](https://github.com/intervention-engine/ie/wiki/Representing-Risk-Scores:-RiskAssessment-vs.-Observation) risk assessments are represented using the FHIR `Observation` resource in Intervention Engine.*

There are two aspects of Risk Assessments that require some special attention:

1.	The ability to filter on the *most recent* risk assessment score (ignoring past scores).
2.	The ability to sort and page patients based on *most recent* risk assessment score (ignoring past scores).

In order to support the risk trend graph, we will have a history of risk assessment scores -- but many other aspects of the UI are only concerned with the most recent risk assessment score *for each risk assessment type* for each patient. FHIR doesn't allow for filtering or pulling this data in an efficient way.

There are several possible approaches, listed below. Of these, the first and second seem the most promising. The third is near enough to the second, that we probably should discount it. The last two seem to be too much effort for the value we would receive (IMO).

Use MOST_RECENT Tag
===================

FHIR supports the notion of tags. For this approach, we will use tags to mark the most recent risk assessment of each type (for each patient). FHIR tags are `Coding`s, so they require a `system` and a `code`. Intervention Engine tags for *most recent risk assessments* should use the system `http://interventionengine.org/tag` and code `MOST_RECENT`.

Tagging can be done via notifications: whenever an RA is added or updated, query all similar RA's (same patient and same assessment type), remove the `MOST_RECENT` tag from the previously most recent and apply it to the new most recent.

**To Filter by Score:**

Query `Observation` by `patient`, `code` (representing the assessment type), `_tag=http://interventionengine.org/tag|MOST_RECENT`, and `value-quantity` (representing the score).

**To Sort and Page Patients by Risk Score:**

Ideally, we could query on `Patient` and somehow sort by the most recent risk assessment, but FHIR does not provide a reasonable way to do this. Instead we must query by `Observation` and pull in the patients. Query `Observation` by `code` (representing the assessment type), `_tag=http://interventionengine.org/tag|MOST_RECENT`, `_include=Observation:patient`, and sort by `value-quantity`. *NOTE: This will exclude patients who do not have a record of the requested risk assessment.*

| Pros                                       | Cons                                             |
|--------------------------------------------|--------------------------------------------------|
| Uses vanilla FHIR                          | Data maintenance burden                          |
| Straight-forward to understand / implement | Potential performance issues                     |
| Can filter and sort on risk score          | Excludes patients without risk assessment scores |

Create a Special FHIR \_query or Operation
==========================================

Create a very customized behavior as either a special `_query` or a FHIR operation. It can return a list of patients with the most recent of each risk assessment type. It -- or another `_query` / operation -- can also filter on the most recent risk assessment scores.

| Pros                                                   | Cons                          |
|--------------------------------------------------------|-------------------------------|
| Can do pretty much whatever we want since it is custom | Outside FHIR spec             |
|                                                        | Won't work with other servers |
|                                                        | Not generalized               |

Pro or Con: If it uses only FHIR queries underneath, it still works against vanilla FHIR servers, BUT likely has performance issues.

**To Filter by Score:** TBD if this approach is chosen

**To Sort and Page Patients:** TBD if this approach is chosen

Create a Special IE Controller
==============================

Similar to above, but rather than a FHIR `_query` / operation, just do an IE controller.

| Pros                                                   | Cons                            |
|--------------------------------------------------------|---------------------------------|
| Can do pretty much whatever we want since it is custom | Outside FHIR spec               |
|                                                        | Won't work with other servers   |
|                                                        | Not generalized                 |
|                                                        | Doesn't even pretend to be FHIR |

Pro or Con: If it uses only FHIR queries underneath, it still works against vanilla FHIR servers, BUT likely has performance issues.

**To Filter by Score:** TBD if this approach is chosen

**To Sort and Page Patients:** TBD if this approach is chosen

Introduce \_revinclude:query
============================

This allows a `_revinclude` to be further refined with other search parameters. By refining with`_sort`, `_count`, and `code`, we can get back just the most recent `Observation` of a certain risk assessment type (e.g., Stroke).

Example:

[http://localhost:3001/Patient?_revinclude:query=Observation:patient|_sort:desc=date%26_count=1%26code=http://interventionengine.org/risk-assessment|CHADS](http://localhost:3001/Patient?_revinclude:query=Observation:patient|_sort:desc=date%26_count=1%26code=http://interventionengine.org/risk-assessment|CHADS)

| Pros                     | Cons                                               |
|--------------------------|----------------------------------------------------|
| Flexible                 | Only viable in combination with `MOST_RECENT` tags |
| General                  | Outside FHIR spec                                  |
| Might get into FHIR spec | Limited to one method at a time                    |
|                          | Need to escape sub-query                           |

**To Filter by Score:** *Only possible if we also incorporated the `MOST_RECENT` tag into the _revinclude query.*

**To Sort and Page Patients:** *Only possible if we invented some mechanism to sort by a _revincluded object. Otherwise we'd have to take the approach noted in the section on tagging most recent observations.*

Introduce \_revinclude:refine
=============================

This is similar to the approach above, but splits into multiple query params to avoid needing to URL-encode the whole sub-query

Example:

[http://localhost:3001/Patient?_revinclude=Observation:patient&_revinclude:refine=Observation:patient|_sort:desc=date&_revinclude:refine=Observation:patient|_count=1&_revinclude:refine=Observation:patient|code=http://interventionengine.org/risk-assessments|CHADS](http://localhost:3001/Patient?_revinclude=Observation:patient&_revinclude:refine=Observation:patient|_sort:desc=date&_revinclude:refine=Observation:patient|_count=1&_revinclude:refine=Observation:patient|code=http://interventionengine.org/risk-assessments|CHADS)

| Pros                     | Cons                                               |
|--------------------------|----------------------------------------------------|
| Flexible                 | Only viable in combination with `MOST_RECENT` tags |
| General                  | Outside FHIR spec                                  |
| Might get into FHIR spec | Limited to one method at a time                    |
|                          | Verbose                                            |

**To Filter by Score:** *Only possible if we also incorporated the `MOST_RECENT` tag into the _revinclude query.*

**To Sort and Page Patients:** *Only possible if we invented some mechanism to sort by a _revincluded object. Otherwise we'd have to take the approach noted in the section on tagging most recent observations.*
