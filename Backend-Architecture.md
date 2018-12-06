Path of data flow:
User →  Zuul Filter → Gateway Service → Our Service → Our Repository

Reservation Service → Resource Command → [Hystrix Circuit Breaker] → Resource Feign

The flow of data starts when a user sends HTTP request to the server at port 8888. Zuul Gateway Service receives that request. A PRE-type filter is applied for authentication. This filter contacts the Slack API to confirm the user has permission to proceed and make requests to the server. The Gateway service then refers to the locations registered in the Eureka Discovery Server, and then sends the request to the designated server.
Requests that are directed to the Resource server will start at the Resource controller as mapped, then will be sent to the service layer for processing, the Repository for data access, and finally the database for retrieve information. 
Requests directed to the Reservation Service will follow the same controller to service to repository pattern. However, some reservation requests require information from the resources. This is handled via a Spring Boot Feign, and secured with Hystrix fallbacks.
For example, a request to retrieve a user’s upcoming reservations will be sent first to the Reservation Controller, then the Reservation Service. From there, a method will be called in the Resource Command asking for Resources based on user input. The resource command will then call a method in the resource feign to retrieve that data. If the Resource Service isn’t available, the fallback method provided will run instead. Hystrix monitors the Resource Service and provides functionality for the circuit-breaker design pattern by isolating the feign client and running the fallback method when needed. This is why we need the Resource Command class; Hystrix protects the feign here. If the call to the resource is successful, the calling method in the Reservation Service will receive a list of resources to process as needed. Finally, a response is sent back to the user.

Gateway Service:
→ Zuul Filter for authentication
→ Forwards request to appropriate service.

Reservation Service:
    → Reservation Controller
    → Reservation Service
    → Resource Repository
    → PostgreSQL Database
As needed: 
→ Resource Command class
→ Resource Feign

Resource Service:
    → Resource Controller
    → Resource Service
    → Resource Repository
    → PostgreSQL Database

Search Functionality
    Search functionality can be handled in the form of a Data Transfer Object (DTO) as the request parameter. Spring Data can search by Example. Example is a, meaning it will find data in the table where the non-null values match. The DTO will hold fields corresponding to searchable values in the respective working model. Once a request comes in, these fields will be transferred to the actual object and sent as an Example to the repository. The Data Transfer Object may just be the actual object being searched for, with the ID set to 0 (as there is a separate search function for id).
Development Note:
** DTO (Data Transfer Object ) 
Possible resources : (They may or may not be helpful, but should direct you to a place to start or at least understand the core principles) 
https://stackoverflow.com/questions/28040379/how-to-map-requestparam-to-object
https://stackoverflow.com/questions/26612404/spring-map-get-request-parameters-to-pojo-automatically

https://smarterco.de/spring-data-jpa-query-result-to-dto/

https://stackoverflow.com/questions/27626825/spring-data-jpa-query-by-example







Resources:
Resource Model:
       private int id;
            private ResourceType type, (enum)
Private Campus campus, (class) - has ID and List<Building>
[USF, Reston, Arlington, WVU, Cuni]
private Building building, (class) - has ID and Campus
    private String name,
    private boolean enabled,
            private boolean retired,
            private LocalDate availableStartDate,
            private LocalTime reservableAfter,
            private LocalTime reservableBefore,
    private List<DayOfWeek> availableDays, (default enum)
            private boolean hasEthernet,
            private boolean hasComputer,
            private int numberOfOutlets,
            private boolean hasMicrophone,

Resource Controller:
GET -  Returns list of resources matching a search request. 
Gets results based on not-null values of ResourceDTO.
@GetMapping(“”)
    public List<Resource> findResources(@RequestParams ResourceDTO resourceDto )

    (ideally, no input returns all resources)

POST -  Create new resource
@PostMapping(“”)
public Resource createResource(@RequestBody Resource resource);

PUT  -  Update Resource 
@PutMapping(“”)
public Resource updateResource(@RequestBody Resource resource);


GET - Return single resource by Id
@GetMapping(“/{$resourceId}”)
    public Resource findResource(@PathVariable int resourceId)

GET - Get list of all campus locations
@GetMapping(“campus”)
    public List<Campus> getCampusList();

GET - Get buildings by campus
@GetMapping(“buildings/{campusId}”)
    public List<Building> getBuildingsByCampus(@PathVariable int campusId)



Reservations:
Model:
private Purpose purpose; (enum)
private LocalDateTime startTime;
private LocalDateTime endTime;
private int resourceID;
@Transient
private Resource resource;
private String userEmail;
private boolean cancelled;
private boolean approved;

Uses Feign ResourceClient / ResourceCommand

HTTP Methods @RequestMapping(“”)


GET  - Get reservations by search criteria
Gets results based on not-null values of ReservationDTO
@GetMapping(“”)
    public List<Reservation> getReservations(
@RequestParam ReservationDTO reservatioDto)

Capability to set if approval for resources is required. This can be done in the form of a global boolean of “requiresApproval”. 
If requiresApproval == true, then when a new reservation is created, set “approved” to false. 
If requiresApproval == false, then when a new reservation is created, set “approved” to true.
Global boolean can be configured in the ConfigurationServer
Stretch goal : Functionality to change this boolean from the front end (If possible)

GET - Get available resources at a particular date and time
    @GetMapping(“resources”)
    public List<Resource> getAvailableResources(
@RequestParams String location,
@RequestParams LocalDateTime startDateTime,
@RequestParams LocalDateTime endDateTime,
@RequestParam Purpose purpose)
Flow:
Get resources at Location which are allowed to be used for Purpose.
Get distinct resourceIds from reservations which conflict with the startDateTime or end DateTime submitted.
Remove those resources from the list
Return the remaining list.

GET - Get reservation by Id
    @GetMapping(“{id}”)
    public Reservation getReservationById(@PathVariable int id);

POST - Create reservation
    @PostMapping(“new”)
    public Reservation createReservation(@RequestBody Reservation reservation)
    Restrictions:
Must have (configurable) ~5 minute window between reservations
If purpose = Purpose.PANEL, resources must be ResourceType.CUBE

POST - Update reservation 
    @PostMapping(“update”)
    public Reservation updateReservation(@RequestBody Reservation reservation)
* Requires Filter: Requester must be the user who created the request or administrator
* Restriction : If reservation status = cancelled, reject request.


Email Service
Emails will be sent from the Reservation service upon the creation of a new reservation.
The Email service will be Amazon SES
To send the email, we will use a JSON template and a DTO containing relevant data. The DTO contains the following Strings:
userName
date
startTime
endTime
resourceName
building
campus
purpose
