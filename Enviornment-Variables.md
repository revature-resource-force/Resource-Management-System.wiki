**Variables Found**
* ${catalina.base} -> [Link](https://github.com/revature-resource-force/Resource-Management-System/blob/mitch-deployment/Servers/Pivotal%20tc%20Server%20Developer%20Edition%20v3.2-config/server.xml) Found on Mitch Deployment Branch not sure what it does...
* ${base.jmx.port} -> [Link](https://github.com/revature-resource-force/Resource-Management-System/blob/mitch-deployment/Servers/Pivotal%20tc%20Server%20Developer%20Edition%20v3.2-config/server.xml) Found on Mitch Deployment Branch not sure what it does...

**Required for the app to run not sure why...**
* SLACK_USER -> Previous iteration pre-baked this into the backend, Do not think they had slack authenticating any more than this user.

* SLACK_PASSWORD -> Previous iteration pre-baked this into the backend, Do not think they had slack authenticating any more than this user.

* REFORCE_SLACK_APP_ID -> Related to the Slack API not sure what it does...

* REFORCE_SLACK_CLIENT_ID -> Related to the Slack API not sure what it does...

* REFORCE_SLACK_CLIENT_SECRET -> Related to the Slack API not sure what it does...

* REFORCE_SLACK_SIGNING_SECRET -> Related to the Slack API not sure what it does...

* REFORCE_WEBCLIENT_URL -> Is the redirect url for the error page on the website

* RMS_APP_PROFILE -> Controls where the application looks for the database. 
Values = clouddev, local, H2 -> correspond to where the database is.
note that the application always looks for the database locally no matter what the value is set to.
