**Required Variables**
* SECRET_KEY: the encryption key for the admin-login-service json web token generator

* KEY_EXPIRATION_TIME: the time in milliseconds for how long a json web token given out by admin login service is valid

* REFORCE_SLACK_APP_ID -> the id that slack gives you to register RMS with your teams slack workspace

* REFORCE_SLACK_CLIENT_ID -> Your client id in your slack workspace

* REFORCE_SLACK_CLIENT_SECRET -> Your code that allows RMS to login to slack with your credentials

* REFORCE_SLACK_SIGNING_SECRET -> Deprecated, slack docs were a little vague on what it does

* REFORCE_WEBCLIENT_URL -> Is the redirect url for the error page on the website

* REFORCE_AWS_KEY -> For access to AWS accounts SES

* REFORCE_AWS_SECRET -> For access to AWS accounts SES

* REFORCE_AWS_SENDER -> Email sender for AWS SES, 

* RMS_APP_PROFILE -> Controls where the application looks for the database. 
Values = clouddev, local -> different profiles in spring. They tell the application where to look for the configuration server

* RMS_APP_DATABASE_PROFILE -> tells RMS which database configuration to use. Database configurations are:

* h2: sets the application up to use an in memory h2 database. This is the suggested profile to run, as it is already set up to go and requires no configuration on your teams part. Also this is the default database profile.

* postgres: points RMS to an externally hosted PostgreSQL database. This profile requires additional environment variables 
to be set and is really a lot of overkill for this demo. NOT A RECOMMENDED PROFILE TO RUN THE APPLICATION UNDER.

the postgres profile requires these environment variables to be set for each microservice that you are running:
* RMS_[MICROSERVICE NAME IN ALL CAPS]_DB_URL
* RMS_[MICROSERVICE NAME IN ALL CAPS]_DB_ROLE
* RMS_[MICROSERVICE NAME IN ALL CAPS]_DB_PASSWORD

