## Setup:
* Register a Google Dev account [here](https://console.developers.google.com/projectselector2/apis/dashboard?pli=1&supportedpurview=project&project&folder&organizationId).
* Create a Google developer project.
* Enable the Google API library in Dev Account.
* Insert the provided [credentials.json](https://github.com/revature-resource-force/rms-reservation-service/blob/cloud-dev/src/main/resources/credentials.json) into src/main/resources of reservation service.
* Allow the app access to the Google Dev account.

## Use:
In order to use the Google Calendar API in Java, it is necessary to have these maven dependencies included within the pom.xml file.

* In order to implement the Google Calendar API, it is necessary for us to utilize the credentials of the Google account that is the hub of the Calendar. First establish the application name, JSON factory, tokens directory path, scopes of the calendar permission, and the credentials file path. 
* Next is the creation of the authorized credential object that builds the code flow and triggers the authorization request using HTTP.
* In the saveReservationsWithDTO() method, the saved reservation's details are grabbed and used to create a Google calendar event that is inserted into the user's primary calendar.