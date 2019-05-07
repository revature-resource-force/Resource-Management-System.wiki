***This page is dedicated to mapping out which microservices depend on each other, and where their various configuration files are located.***

## All microservices need config to be up first
* config: port 8888
* all configuration file paths should start with https://github.com followed by path provided in microservces
* configuration file path /revature-resource-force/rms-config/src/main/resources/application.yml

## Configuration
depends on: Config doesn't depend on any microservice. Needs to be the first microservice run.
* configuration file path /revature-resource-force/rms-config-files
* [rms-confg-files link](https://github.com/revature-resource-force/rms-config-files)

## Discovery (Eureka)
depends on: Config
* configuration file path /revature-resource-force/rms-discovery/blob/cloud-dev/src/main/resources/bootstrap.yml
* note: this may be the configuration file associated with the cloud dev branch
* [rms-discovery link](https://github.com/revature-resource-force/rms-discovery/tree/cloud-dev)

## Gateway (Zuul)
depends on: Config, Discovery
* configuration file path revature-resource-force/rms-gateway/blob/cloud-dev/src/main/resources/bootstrap.yml
* note: this may be the configuration file associated with the cloud dev branch
* [rms-gateway link](https://github.com/revature-resource-force/rms-gateway/blob/cloud-dev/src/main/resources/bootstrap.yml)

## Reservation
depends on: Config, Discovery, Gateway
* configuration file path /revature-resource-force/rms-reservation-service/blob/cloud-dev/src/main/resources/bootstrap.yml
* note: this may be the configuration file associated with the cloud dev branch
* [rms-reservation-service link](https://github.com/revature-resource-force/rms-reservation-service/blob/cloud-dev/src/main/resources/bootstrap.yml)

## Resource
depends on: Config, Discovery, Gateway, Reservation
* configuration file path /revature-resource-force/rms-resource-service/blob/cloud-dev/src/main/resources/bootstrap.yml
* note: this may be the configuration file associated with the cloud dev branch
* [rms-resource-service link](https://github.com/revature-resource-force/rms-resource-service/tree/cloud-dev)

## Email
depends on: Config, Discovery, Gateway, Reservation, Resource
* configuration file path /revature-resource-force/rms-email-service/blob/cloud-dev/src/main/resources/bootstrap.yml
* note: this may be the configuration file associated with the cloud dev branch
* [rms-email-service link](https://github.com/revature-resource-force/rms-email-service/tree/cloud-dev)
