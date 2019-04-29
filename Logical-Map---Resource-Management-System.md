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
    * **RegisterController** -> Verifies email after clicking on confirm link and stores approved admin in database
    * **AdminDTO** -> A Bean, does not persist
    * **AdminModel** -> Mapped Spring Bean
    * **VerificationEmail** -> Java Bean, not persisted, Format/values for email
    * **AdminRepository** -> Database queries, updates admin status to "approved"
    * **AdminService** -> Sets/Gets, Approves account, and persists an Admin when verified.
    * **RegistrationService** -> Email URI + Registration URI and enviornment variables. Registers and validates, sends confirmation email. Unique User ID for verification code
  * ### Email -> Depends on ConfigServer
    * **EmailTemplates**
      * Verification 
      * Cancellation
      * Confirmation
    * **Methods**
      * **sendEmail** -> Method that makes an email with the param and uses AWS email service to send the created email object.
      * **sendTemplatedEmail** -> Method that sends templated email with the template data and uses AWS email service to send the templated email object.

  * ### Reminder -> Depends on ConfigServer
    * ### EmailReminderController
      * **newReminder** -> Gets the ReservationEmail Object from the Email microservice, sets thre reminder date by subtracting an hour or 24 hours to the object. Then sends the new object to the repository service to be saved in the database.
      * **updateReminder** -> Gets the ReservationEmail Object from the Email microservice. Then update an entity with the same id.
      * **deleteReminder** -> Gets the ReservationEmail Object from the Email microservice, sets the reminder date by subtracting an hour or 24 hour to the object. Then sends the new object to the repository service to be deleted from the database.
      * **setReminder** -> Gets the ReservationEmail Object from the Email microservice, sets the reminder date by subtracting an hour or 24 hours to the object. Then sends the new object to the repository service to be saved in the database.
  * ### Reservation -> Not Dependent
      * **Controllers**
        * **UserContoller** -> Communicates with the User service allowing for access to the database. The controller selects a method by its mapping
        * **ReservationController** -> Communicates with the reservation service allowing for access to the database. The controller selects a method by its mapping.
      * **DTO's**
        * **GoogleDTO** -> Data transfer object for the response from the Google Calendar API, we don't think it does anything
        * **ReservationDTO** -> Reservation constructor 
        * **SlackDTO** -> Creates data transfer object to communicate with Slack API??
      * **Enumerations**
        * **Purpose** -> interview/panel
        * **Type** -> cubicle/office
      * **Exceptions**
        * **Bad request** -> 
        * **Not found** -> cubicle/office
      * **Feign**
        * **ResourceClient** -> Resource DAO with methods to access database object
      * **Models**
        * Building
        * Campus
        * Reservation
        * ReservationEmail
        * Resource
        * User
      * **Repositories**
        * **ReservationRepository** -> SQL statements to read, list or delete data
        * **UserRepository** -> SQL statements to read, list or delete data (Optional?)
      * **Services**
        * **ReservationService** -> Perform the SQL statements from repository
        * **UserService** -> Perform the SQL statements from repository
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