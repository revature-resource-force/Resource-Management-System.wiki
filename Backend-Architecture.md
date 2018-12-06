# Path of data flow:
_Request from the user_
User → sends HTTP Request →<br>
→  Zuul Filter <br>
→ Gateway Service <br>
→ Our Service <br>
→ Our Repository<br>

_Path of data through the Reservation service:<br>_
→ HTTP request from Gateway Service → <br>
→ Reservation Service<br> 
→ Resource Command <br>
→ [Hystrix Circuit Breaker]<br> 
→ Resource Feign

 &nbsp; &nbsp; &nbsp; &nbsp;The flow of data starts when a user sends HTTP request to the server at port 8888. Zuul Gateway Service receives that request. A PRE-type filter is applied for authentication. This filter contacts the Slack API to confirm the user has permission to proceed and make requests to the server. The Gateway service then refers to the locations registered in the Eureka Discovery Server, and then sends the request to the designated server.

 &nbsp; &nbsp; &nbsp; &nbsp;Requests that are directed to the Resource server will start at the Resource controller as mapped, then will be sent to the service layer for processing, the Repository for data access, and finally the database for retrieve information. 

 &nbsp; &nbsp; &nbsp; &nbsp;Requests directed to the Reservation Service will follow the same controller to service to repository pattern. However, some reservation requests require information from the resources. This is handled via a Spring Boot Feign, and secured with Hystrix fallbacks.

 &nbsp; &nbsp; &nbsp; &nbsp;For example, a request to retrieve a user’s upcoming reservations will be sent first to the Reservation Controller, then the Reservation Service. From there, a method will be called in the Resource Command asking for Resources based on user input. The resource command will then call a method in the resource feign to retrieve that data. If the Resource Service isn’t available, the fallback method provided will run instead. Hystrix monitors the Resource Service and provides functionality for the circuit-breaker design pattern by isolating the feign client and running the fallback method when needed. This is why we need the Resource Command class; Hystrix protects the feign here. If the call to the resource is successful, the calling method in the Reservation Service will receive a list of resources to process as needed. Finally, a response is sent back to the user.

**Gateway Service:**<br>
→ Zuul Filter for authentication<br>
→ Forwards request to appropriate service.

**Reservation Service:**<br>
    → Reservation Controller<br>
    → Reservation Service<br>
    → Resource Repository<br>
    → PostgreSQL Database<br>
As needed: <br>
→ Resource Command class<br>
→ Resource Feign<br>

**Resource Service:**<br>
    → Resource Controller<br>
    → Resource Service<br>
    → Resource Repository<br>
    → PostgreSQL Database<br>

### Search Functionality
 &nbsp; &nbsp; &nbsp; &nbsp; Search functionality can be handled in the form of a Data Transfer Object (DTO) as the request parameter. Spring Data can search by Example. Example is a, meaning it will find data in the table where the non-null values match. The DTO will hold fields corresponding to searchable values in the respective working model. Once a request comes in, these fields will be transferred to the actual object and sent as an Example to the repository. The Data Transfer Object may just be the actual object being searched for, with the ID set to 0 (as there is a separate search function for id). <br>
_Development Note: <br>_
_** DTO (Data Transfer Objects)  <br>_
See: 
https://lankydanblog.com/2017/03/11/passing-data-transfer-objects-with-get-in-spring-boot/

## Resources:
<u>Resource Model:</u>
 private int id;
 private ResourceType type, (enum)
 private Campus campus, (class) - has ID and List<Building>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [USF, Reston, Arlington, WVU, Cuni]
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
    public List<Resource> findResources(Resource resource)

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



## Reservations:
Model: <br>
private Purpose purpose; (enum)<br>
private LocalDateTime startTime;<br>
private LocalDateTime endTime;<br>
private int resourceID;<br>
@Transient<br>
private Resource resource;<br>
private String userEmail;<br>
private boolean cancelled;<br>
private boolean approved;

<I> Uses Feign ResourceClient / ResourceCommand </I>

HTTP Methods @RequestMapping(“”)

GET  - Get reservations by search criteria<br>
Gets results based on not-null values of Reservation input<br>
@GetMapping(“”)
    public List<Reservation> getReservations(
@RequestParam Reservation reservation)

Capability to set if approval for resources is required. This can be done in the form of a global boolean of “requiresApproval”. <br>
If requiresApproval == true, then when a new reservation is created, set “approved” to false. <br>
If requiresApproval == false, then when a new reservation is created, set “approved” to true.<br>
Global boolean can be configured in the ConfigurationServer<br>
Stretch goal : Functionality to change this boolean from the front end (If possible)<br>

GET - Get available resources at a particular date and time<br>
    @GetMapping(“resources”)<br>
    public List<Resource> getAvailableResources(<br>
@RequestParams String location,<br>
@RequestParams LocalDateTime startDateTime,<br>
@RequestParams LocalDateTime endDateTime,<br>
@RequestParam Purpose purpose)<br>
Flow:<br>
Get resources at Location which are allowed to be used for Purpose.<br>
Get distinct resourceIds from reservations which conflict with the startDateTime or end DateTime submitted.<br>
Remove those resources from the list<br>
Return the remaining list.<br>

GET - Get reservation by Id<br>
    @GetMapping(“{id}”)<br>
    public Reservation getReservationById(@PathVariable int id);<br>

POST - Create reservation<br>
    @PostMapping(“new”)<br>
    public Reservation createReservation(@RequestBody Reservation reservation)<br>
    Restrictions:<br>
Must have (configurable) ~5 minute window between reservations<br>
If purpose = Purpose.PANEL, resources must be ResourceType.CUBE<br>

POST - Update reservation <br>
    @PostMapping(“update”)<br>
    public Reservation updateReservation(@RequestBody Reservation reservation)<br>
* Requires Filter: Requester must be the user who created the request or administrator<br>
* Restriction : If reservation status = cancelled, reject request.<br>


### Email Service
Emails will be sent from the Reservation service upon the creation of a new reservation.<br>
The Email service will be Amazon SES<br>
To send the email, we will use a JSON template and a DTO containing relevant data. The DTO contains the following Strings:<br>
userName<br>
date<br>
startTime<br>
endTime<br>
resourceName<br>
building<br>
campus<br>
purpose<br>
