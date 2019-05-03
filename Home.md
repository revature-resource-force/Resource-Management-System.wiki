# Resource-Management-System Wiki

The purpose of this application is to facilitate the rental of various resources (rooms, projectors, etc) across various revature locations

## Setup

**Requirements**
1. Meta Git
   * Tool for simpler handling of Git submodules.
   * Installation
     * `npm i -g meta`

**Installation**
1. `meta git clone https://github.com/1809-Spark-usf/Resource-Management-System.git`
   * This will clone this repo and all the modules as well.
   ** This will not clone all repositories.

2. you will need to register the application with your teams slack channel. First go to [here](https://api.slack.com/)

3. next hit create app

4. name it RMS-Resource-Force

5. add it to your workspace

6. under features and functionality select permissions

7. for redirect URL enter `http://localhost:4200/loading`. Make sure to press add url, and save url

8. Under scopes in the drop down select all fields under sign in with slack

9. go to the top of the page and hit install app

10. In the left hand corner you'll see a list titled settings. Click on the basic information tab

11. Under the app credentials tab you'll see: App ID, Client ID, and Client Secret

12. copy each of those fields and set them as environment variables. The variable names need to be REFORCE_SLACK_APP_ID, REFORCE_SLACK_CLIENT_ID, REFORCE_SLACK_CLIENT_SECRET, REFORCE_SLACK_SIGNING_SECRET, REFORCE_WEBCLIENT_URL. YOU NEED TO LOGOUT AND LOG BACK IN AGAIN FOR THESE VARIABLES TO BE SET IN WINDOWS

13. REFORCE_WEBCLIENT_URL will be `http://localhost:4200` if you are serving the app out of VSCode.

14. Next find your local copy of this [file](https://github.com/revature-resource-force/rms-webclient/blob/cloud-dev/src/environments/environment.ts) replace all of the fields with the ones you just obtained from slack. NOTE: this file is located on the cloud-dev branch.

15. Now you should be able to sign in with slack on the web page. EACH PERSON WHO WANTS TO USE THE FRONT END OF THE SITE MUST FOLLOW THESE STEPS. Basically this app is only set up to be used by one person for the demo.

   
  ## Environment
  A list of required environment variables and their purpose has its own page, [Enviornment Variables](https://github.com/revature-resource-force/Resource-Management-System/wiki/Enviornment-Variables)
 
  ## Startup Order For Micro Services
  Must start the infrastructure microservices first and in this order:
  1. Config
  2. Discovery
  3. Gateway
  
  Then start
  1. reservation
  2. resource
  
  All other services can be started in any order, as far as we can tell