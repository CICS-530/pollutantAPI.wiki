#CICS 530 Pollutant API Wiki

## This is the wiki for the Pollutant REST API.

This REST API is designed for those that wish to poll the CHE database (current as of December 2014) for relevant health information regarding links between diseases and toxins that are found in the environment.

Being a REST API, most requests are made using the typical `HTTP` methods, but in the current state, we are limiting requests to only use the `GET` method for now.

In the future we may add the ability to add to the database, as well as implement a real-time air-pollution API as well.