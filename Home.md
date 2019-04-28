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
   
  ## Environment
  A list of required environment variables, and their purpose has its own page Environment Variables  
 
  ## Startup Order For Micro Services
  Must start the infrastructure microservices first and in this order:
  1. Config
  2. Discovery
  3. Gateway
  
  Then start
  1. reservation
  2. resource
  
  All other services can be started in any order, as far as we can tell