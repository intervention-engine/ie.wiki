Requirements
============

_NOTE: This document should be updated to reflect using `Observation` rather than `RiskAssessment`._

There are two aspects of Risk Assessments that require some special attention:

1.	The ability to filter on the *most recent* risk assessment score (ignoring past scores).
2.	The ability to sort and page patients based on *most recent* risk assessment score (ignoring past scores).

In order to support the risk trend graph, we will have a history of risk assessment scores -- but many other aspects of the UI are only concerned with the most recent risk assessment score *for each risk assessment type* for each patient. FHIR doesn't allow for filtering or pulling this data in an efficient way.

Use MOST_RECENT Tag
===================

Maintain the data such that the most recent RiskAssessment of a given type has the "MOST_RECENT" tag applied to it. This can be done via notifications: whenever an RA is added or updated, query all similar RA's (same patient and same method) remove the "MOST_RECENT" tag from the previously most recent and apply it to the new most recent.

**To Filter by Score:** Query RiskAssessment by patient, MOST_RECENT tag, method, and risk score

**To Sort and Page Patients:** Query RiskAssessment by MOST_RECENT tag, `_include` patient, and sort by risk score

| Pros                                       | Cons                         |
|--------------------------------------------|------------------------------|
| Uses vanilla FHIR                          | Data maintenance burden      |
| Straight-forward to understand / implement | Potential performance issues |
| Can filter on risk score                   |                              |

Pro or Con: Can sort patients by risk scores, but... need to search on RiskAssessment with `_include` of Patient

Create a Special FHIR _query or Operation
=========================================

Create a very customized behavior as either a special `_query` or a FHIR operation. It can return a list of patients with the most recent of each RiskAssessment method. It -- or another `_query` / operation -- can also filter on the most recent risk assessment scores.

| Pros                                                   | Cons                          |
|--------------------------------------------------------|-------------------------------|
| Can do pretty much whatever we want since it is custom | Outside FHIR spec             |
|                                                        | Won't work with other servers |
|                                                        | Not generalized               |

Pro or Con: If it uses only FHIR queries underneath, it still works against vanilla FHIR servers, BUT likely has performance issues.

**To Filter by Score:** TBD

**To Sort and Page Patients:** TBD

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

**To Filter by Score:** TBD

**To Sort and Page Patients:** TBD

Introduce _revinclude:query
===========================

This allows a `_revinclude` to be further refined with other search parameters. By refining with`_sort`, `_count`, and `method`, we can get back just the most recent RiskAssessment of a certain method (e.g., Stroke).

Example:

```
http://localhost:3001/Patient?_revinclude:query=RiskAssessment:subject:_sort:desc=date%26_count=1%26method=http://interventionengine.org/risk-assessments|CHADS
```

| Pros                     | Cons                                           |
|--------------------------|------------------------------------------------|
| Flexible                 | **Can't sort patients by risk (paging issue)** |
| General                  | **Can't filter on most recent risk score**     |
| Might get into FHIR spec | Outside FHIR spec                              |
|                          | Limited to one method at a time                |
|                          | Need to escape sub-query                       |

**To Filter by Score:** *Not possible, since filtering by score would possibly eliminate the most recent assessment from the results, erroneously returning a stale risk assessment.*

**To Sort and Page Patients:** *Not possible. If searching on Patient with `_revinclude`, no way to sort on the score. If searching on RiskAssessment with _include, no way to identify the most recent.*

Introduce _revinclude:refine
============================

This is similar to the approach above, but splits into multiple query params to avoid needing to URL-encode the whole sub-query

Example:

```
http://localhost:3001/Patient?_revinclude=RiskAssessment:subject&_revinclude:refine=RiskAssessment:subject:_sort:desc=date&_revinclude:refine=RiskAssessment:subject:_count=1&_revinclude:refine=RiskAssessment:subject:method=http://interventionengine.org/risk-assessments|CHADS
```

| Pros                     | Cons                                           |
|--------------------------|------------------------------------------------|
| Flexible                 | **Can't sort patients by risk (paging issue)** |
| General                  | **Can't filter on most recent risk score**     |
| Might get into FHIR spec | Outside FHIR spec                              |
|                          | Limited to one method at a time                |
|                          | Verbose                                        |

**To Filter by Score:** *Not possible, since filtering by score would possibly eliminate the most recent assessment from the results, erroneously returning a stale risk assessment.*

**To Sort and Page Patients:** *Not possible. If searching on Patient with `_revinclude`, no way to sort on the score. If searching on RiskAssessment with _include, no way to identify the most recent.*
