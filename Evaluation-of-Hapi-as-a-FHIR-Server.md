# Overview

This is a quick evaluation of using the [Hapi](http://jamesagnew.github.io/hapi-fhir/) FHIR server as the base server for Intervention Engine. While Intervention Engine tries to use "plain" FHIR, or FHIR without any profiles.

## Architecture

Hapi is a Java-based implementation of FHIR. The project generates its representation of FHIR using a tool called [Tinder](https://github.com/jamesagnew/hapi-fhir/tree/master/hapi-tinder-plugin). Tinder is a plugin for the Maven build system that appears to be independent of the HL7 FHIR tool chain. Tinder has a [copy of the FHIR spreadsheets](https://github.com/jamesagnew/hapi-fhir/tree/master/hapi-tinder-plugin/src/main/resources/res/dstu2) in its repo that it uses.

Hapi stores FHIR objects in a relational database. The database is comprised of two main tables. One table is used to represent resources in blob format. The other is used for search facets, where individual pieces of data from the resources are pulled out so that they can be used for search.

Hapi interacts with the relational database using JPA. For the search facet table, it may result in multiple tables in the database depending on the type of the data being faceted. I just couldn't tell by the JPA annotations.

## Pros

Hapi has very good support for the FHIR specification. Per the Crucible tests, it is one of the best servers as defined by compliance to the FHIR specification. It has support for chained queries, which can be useful when trying to do complex queries with plain FHIR.