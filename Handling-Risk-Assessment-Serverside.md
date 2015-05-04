This is a guide for risk assessment on the server side for Intervention Engine

# Goals

Intervention Engine can calculate risks for patients on the client side in Ember.js. This works well when viewing a single patient, but there are situations where we will need to calculate serverside. This includes cases where we would like to sort all patients in the database by risk. This would allow us to show the top n riskiest patients in the system. There are also cases where we would want to show a list of patients meeting a specific risk level. Attempting these scenarios client side is impractical.

# Requirements

* This solution must let the client specify a risk model
* The solution should attempt to use only the FHIR specification
* Must allow for sorting and limiting of results
* Must allow for maximum, minimum or exact risk levels