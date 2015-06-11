## Overview

Maintaining a custom FHIR server is probably not a viable long term solution.  Using an existing 3rd party server would reduce development and maintenance costs, allowing us to focus on the _additional value_ that Intervention Engine brings to the table.  In addition, if we could rely on only a vanilla FHIR server, we open up many more deployment opportunities for IE.

## Things That Break and How To Fix Them

Currently, IE has some custom functionality built into the system.  Moving to a 3rd party server will require us to support these features in other ways.  Our goal should be to leverage features of the FHIR specification as much as possible-- falling back to custom solutions only when absolutely necessary.

### Patient Lists and InstaCounts

The UI queries the server for patient lists and instacounts based on population criteria.  It uses the FHIR DSTU1 Query resource and is backed by a custom _Fact_ collection in Mongo DB.  The Query resource has been deprecated and _facts_ are not a feature of FHIR (that sounds like I am making an accusation, doesn't it?).  The following are potential solutions:

1. Construct and execute complex FHIR searches to get the data necessary and perform calculations client-side.  This is likely ugly and inefficient, but it would work w/ vanilla FHIR servers.  It also doesn't support re-use in other clients / apps.
2. Create custom operations described by a FHIR DSTU2 [OperationDefinition](http://www.hl7.org/implement/standards/fhir/2015May/operationdefinition.html) resource.  This will require custom code in the FHIR server.
3. Create a custom server with endpoints that contruct and execute complex FHIR queries to get the data necessary and perform calculations.  This is similar to option #1, but keeps complexity out of the client.
4. Create a custom server with endpoints that query the backend database to get patients and calculations.  This is the most efficient, but also ties us in the most to a specific database and FHIR server implementation.

### Filters

The IE server currently stores named filters corresponding to populations that have been built (I think).  To be 100% honest, I'm not sure exactly what they are or how they're used-- but they look to be tied to some aspects of UI as well.  Some potential solutions:

1. Profile FHIR DSTU2 [Basic](http://www.hl7.org/implement/standards/fhir/2015May/basic.html) to support the storage and retrieval of filters.  This will require custom work in the FHIR server or our own mini-FHIR-server to serve up just that profile.
2. Treat this strictly as a server-side UI component that should be supported by our own custom non-FHIR server.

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
2. Create a custom operation described by a FHIR DSTU2 [OperationDefinition](http://www.hl7.org/implement/standards/fhir/2015May/operationdefinition.html) resource.  This will require custom code in the FHIR server.
3. Create our own server that can accept a notification count request and query the back-end database.  This would tie us to a specific database (and by extension, FHIR server).
4. The FHIR specification does not specify any behavior for the HTTP HEAD method, but it might be possible that a 3rd party implementation supports HEAD to return metadata of search results (like a count).  This, however, would likely require a search query per patient.

### Server-Side Risk

The IE server provides a custom endpoint that returns server-side risk scores for all patients.  The FHIR specification supports Risk Assessment storage, but not calculation.  The following are the potential approaches:

1. Create a custom operation described by a FHIR DSTU2 [OperationDefinition](http://www.hl7.org/implement/standards/fhir/2015May/operationdefinition.html) resource.  This will require custom code in the FHIR server.  This may also require profiling [Basic](http://www.hl7.org/implement/standards/fhir/2015May/basic.html) to store wheel definitions.
2. [PROPOSED APPROACH] Create a microservice that can calculate custom risk models against patient data on a FHIR server.  This microservice will store the calculations back to the FHIR server using the FHIR DSTU2 [RiskAssessment](http://www.hl7.org/implement/standards/fhir/2015May/riskassessment.html) resource.  Calculations can be done in batch and/or as a response to a notification.  The wheel can be stored in a profile of [Basic](http://www.hl7.org/implement/standards/fhir/2015May/basic.html) -- which can be supported by the target FHIR server or by a mini-FHIR-server that supports just that profile.

### Authentication

The IE server will support authentication on the backend, storing user data and providing session tokens to ember-simple-auth on the frontend. According to the FHIR spec: "A production FHIR system will need some kind of security sub-system that administers users, user authentication and user-authorization. Where this sub-system fits into the deployment architecture is a matter for system design." The following are potential approaches:

1. Use an external authorization mechanism (OAuth2, OpenID Connect)
2. Add authentication functionality to the proposed custom server for Patient Lists and InstaCounts solution 3.
3. Create a microservice to handle authentication (this would worry me, too many microservices feels like fragmenting the project)
