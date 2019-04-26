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
    * AdminController 
    * LoginController
  * ### Register -> Depends on ConfigServer and EmailService
    * RegisterController
  * ### Email -> Depends on ConfigServer
    * EmailModel
      * Verification 
      * Cancellation
      * Confirmation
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