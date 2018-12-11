In order to implement the Slack API, it is necessary for us to utilize the credentials of the user’s Slack account that will connect them to the Revature Slack App. We have established this through the use of environmental variables.

* SLACK_USER
* SLACK_PASSWORD

The information will be stored within these variables and leveraged within our application to get access to the Slack API.

The implementation on the backend will utilize the information gained on the front-end and use the authorization code to get the access token so that our application can gather the user’s information. The getAccessToken() method will take the authorization code as its parameter and return the user’s information to the front-end.

It accomplishes this by contacting the Slack API with the Slack App credentials, the redirect uri, and the authorization code being sent to the oauth access point in an url, which the Slack API sends the access token with the user’s information in return.

When it returns the user’s information, it is run through code to sort through the information to narrow it down to the code that is used within our application.
