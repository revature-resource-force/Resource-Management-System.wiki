**Tables: [Values were found here](https://github.com/revature-resource-force/rms-reservation-service/blob/cloud-dev/src/main/resources/data.sql)**
* campuses -> 2 places *Values: (id, name)
* buildings -> Buildings within the campuses *Values: (id, name, campus_id)
* resources -> Rooms available in the buildings *Values: (id, type, building_id, name, disabled, inactive, retired, available_start_date, reservable_after, reservable_before, has_computer, number_of_outlets, has_microphone, has_ethernet)

**Database exists locally and is run on H2 on startup.**
* Each microservice runs its own database. 
* Resources are held on localhost:4000/h2-console -> microservice needs to be running

**_If you need more information on H2 follow this [link](https://o7planning.org/en/11893/integrating-spring-boot-jpa-and-h2-database)_**