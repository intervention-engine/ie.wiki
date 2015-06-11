## Overview

Maintaining a custom FHIR server is probably not a viable long term solution.  Using an existing 3rd party server would reduce development and maintenance costs, allowing us to focus on the _additional value_ that Intervention Engine brings to the table.  In addition, if we could rely on only a vanilla FHIR server, we open up many more deployment opportunities for IE.

## Things That Break and How To Fix Them

Currently, IE has some custom functionality built into the system.  Moving to a 3rd party server will require us to support these features in other ways.  Our goal should be to leverage features of the FHIR specification as much as possible-- falling back to custom solutions only when absolutely necessary.

### Notifications

IE provides notifications for certain events, such as inpatient admissions, ER visits, etc.  Currently, we generate notifications in the IE server by hooking into _EncounterCreate_.  This is the type of server customization we hope to avoid.  The following are potential solutions:

1. Use the FHIR [Subscription](http://www.hl7.org/implement/standards/fhir/2015May/subscription.html) resource.  This is a perfect solution, except that it's listed as a "candidate resource" -- so won't likely be in DSTU2 and won't likely be supported by 3rd party servers.
2. Poll on [_history](http://www.hl7.org/implement/standards/fhir/2015May/http.html#history), using the _since_ tag.  I expect this is well-supported, but introduces some lag in notifications and may have scalability issues in large systems.
3. Build notification generation into our uploader.  This probably works fine as long as the uploader is the _only_ source of data for the server.  It won't work for FHIR servers that are deployed and in use in real environments.
4. Utilize a feature of the chosen FHIR server (e.g., HAPI's [Interceptor](http://jamesagnew.github.io/hapi-fhir/doc_rest_server_interceptor.html) framework).  This would tie us to a specific server implementation.
5. Utilize a feature of the back-end database (if it supports notifications).  This would require an additional custom server on our end, and it would tie us to a specific database (and by extension, FHIR server).

### Notification Count

The UI queries the server for notification counts (using a custom URL path).  A vanilla FHIR server will obviously not support this custom query.  The following are potential solutions:

1. Query for the notifications and count them client-side.  This is not the most efficient mechanism, but it would work.  We could try to reduce payload by passing the [_summary](http://www.hl7.org/implement/standards/fhir/2015May/search.html#2.1.1.4.7) flag into the search.
2. Add a custom handler to the chosen FHIR server, if it supports it.  This would tie us to a specific server implementation.
3. Create our own server that can accept a notification count request and query the back-end database.  This would tie us to a specific database (and by extension, FHIR server).
4. The FHIR specification does not specify any behavior for the HTTP HEAD method, but it might be possible that a 3rd party implementation supports HEAD to return metadata of search results (like a count).  This, however, would likely require a search query per patient.