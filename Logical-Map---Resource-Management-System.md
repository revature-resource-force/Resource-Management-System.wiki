## Front-End
  * ### Components
    * Login Component 
    * Error Component
    * Success Component
    * Search Component
    * Shared Component
    * Loading Component
    * Home Component
    * Reservations Component
  * ### Models
    * Users
    * Resources
    * Search - dto
    * Reservations
  * ### Services
    * User Service
    * Resource Service
    * Reservation Service
## Middle-End (Microservices)
  * ### Login -> Depends on ConfigServer
    * **AdminController** -> Creates new Admin via AdminSerivce that uses info from an AdminDTO in requestbody.
    * **LoginController** -> Returns relevant Admin that matches login, null if no match.
    * **AdminDTO** -> Admin Bean, not persisted
    * **AdminModel** -> Persisted Admin Bean, mapped to database in 'admin' table.
    * **AdminRepository** -> Interface, provides getAdminByUsername.
    * **AdminService** -> Autowired to AdminRepository, allows for saving/fetching data to/from database.
    * **AuthenticationService** -> Uses AdminService to check if userlogin is valid.
    * **RfAdminLoginServiceApplication** -> Main Driver
  * ### Register -> Depends on ConfigServer and EmailService
    * RegisterController
  * ### Email -> Depends on ConfigServer
    * EmailTemplates
      * Verification 
      * Cancellation
      * Confirmation
    * Methods
      * **sendEmail** -> Method that makes an email with the param and uses AWS email service to send the created email object.
      * **sendTemplatedEmail** -> Method that sends templated email with the template data and uses AWS email service to send the templated email object.

  * ### Reminder -> Depends on ConfigServer
    * EmailReminderController
      * newReminder
      * updateReminder
      * deleteReminder
  * ### Reservation -> Not Dependent
      * UserContoller
      * ReservationController
  * ### Resource -> Depends on Reservation
      * ResourceController
      * Services
        * Campus
        * Resources
      * Models
        * Campus
        * Building
        * Resources
      * Repositories
        * Campus
        * Building
        * Resources