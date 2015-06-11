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