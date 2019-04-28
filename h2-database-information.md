_**On the h2 profile, database exists locally and is run on startup.**_
* Each microservice runs its own database. 
* for each microservice, te database management console can be found at localhost:[microservice port]/h2-console -> microservice needs to be running
  * Saved Setting and Embedded setting should be saved as Generic H2
  * Driver Class should be org.h2.Driver
  * JDBC URL field enter jdbc:h2:mem:db then press connect
  * Login credentials for the database are username = 'SA' and no password is set. 

* Database is created on startup and statements in data.sql file are executed. An example of a data.sql file can be found [here.](https://github.com/revature-resource-force/rms-admin-login-service/blob/master/src/main/resources/data.sql)
* [Resources Documentation here](https://github.com/revature-resource-force/Resource-Management-System/wiki/Resource-Database)

**_If you need more information on H2 follow this [link.](https://o7planning.org/en/11893/integrating-spring-boot-jpa-and-h2-database)_**