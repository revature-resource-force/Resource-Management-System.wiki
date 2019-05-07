***This page is dedicated to mapping out which microservices depend on each other, and where their various configuration files are located.***

## All microservices need config to be up first
* config: port 8888
* configuration file path /revature-resource-force/rms-config/src/main/resources/application.yml

## Eureka
depends on: Config
* configuration file path /revature-resource-force/rms-config/src/main/resources/config/discovery-clouddev
* note: this may be the configuration file associated with the cloud dev branch

## Reservation
depends on: Config, Discovery, Gateway
* configuration file path /revature-resource-force/rms-config/src/main/resources/config/discovery-h2.yml
* notes:

## Resource
depends on: Config, Discovery, Gateway
* configuration file path /revature-resource-force/rms-config/src/main/resources/config/discovery-h2.yml
* notes:

## Configuration
depends on: Config, Discovery, Gateway
* configuration file path /revature-resource-force/rms-config-files
* [Configuration files link](https://github.com/revature-resource-force/rms-config-files)

## Email
depends on: Config, Discovery, Gateway
* configuration file path /revature-resource-force/rms-config/src/main/resources/config/discovery-h2.yml
* notes:

