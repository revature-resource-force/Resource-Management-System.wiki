The backend Concept page shows the ideal configuration, but considering factors, it was not completed. This page outlines and describes issues with the application.

### Problems : 
####  Query by example
Problem: Search functionality is minimal <br>
Search functionality is minimal in the implementation due to not understanding Query By Example in time. Query By Example only works if the object in question has no primitives tracked by hibernate. The models must be updated to have wrapper class data types in order to solve this problem.

#### User services not isolated.
 User services should be isolated, as there is a user object and user information is stored in the database. Currently, the user endpoints and models are stored in the reservation service.

#### Logic:
Reservation logic is housed in the controller, rather than the service layer. 

Campuses should probably have their own controller, although they don't need their own micro service.

#### Google Calendar API:
Problem: The google calendar was not implemented

Considerations: <br>
- Users should be able to add an event to their google calendar<br>
- The Revature google calendar for resources should be updated<br>
- There was not enough time to implement the popup-based google login for authentication.

The Remember Me feature was implemented last-minute as a result of the above considerations, and there was not enough time to complete the calendar.

The flow of data is as follows: <br>
The user click a button the the front end which send then to the google login screen to authorize our application's on their account. The callback URI contains data about the reservation (Alternatively, one could store the reservation in local storage). Google returns the user  to the given callback URI on our application with the code in the URL. From there, our service will read the code and send it to the back end along with the reservation to be added to their calendar. The back-end processes this code by sending it to the google calendar API along with our client ID and a secret key. Google returns a token which grants access to that user's calendar, with READ, WRITE, or READ_WRITE capabilities, depending on the scope determined by the login page). This token has a small window before it expires. 
From here there are two options: <br>
_Option 1_:  The code is sent back to the front end, which will then send the a POST HTTP request with the reservation's information to create the reservation.<br>
_Option 2_: The back-end handles adding the event to the calendar. 

Option 1 flow of data: <br>
Front-end Confirms Reservation -----[Redirected to]---> 
Google Login ----[Redirected with code]-----> 
Front-end Loading Page -----[sends Code]---->
 Back-end ----[Sends Code + secret key]---->
 Google API ----[Sends access token]---> 
Back end -----[Sends Access token]---->
Front-end ---[send Access token + reservation information]---->
Google Calendar ----[Success/failure code]--->
Front-end

- Currently implemented: See the Google Calendar documentation for some work we do have on this. <br>
- Largely, the front-end implementation is the exact same as for the Slack API, as both operate using OAuth

- Here is an untested code snippet which could be used for the google calendar request. It should get the authorization code, but the part that actually inserts the event may need a complete overhaul.
`	public String authorizeCalendar(String code, Reservation reservation) {
		final Map<String, String> env = System.getenv();
		final String client_id = env.get("GOOGLE_CLIENT_ID");
		final String client_secret = env.get("GOOGLE_SECRET");

		
		RestTemplate restTemplate = new RestTemplate();
		String url = "https://www.googleapis.com/oauth2/v4/token";
		
		HttpHeaders headers = new HttpHeaders();
		headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
		MultiValueMap<String, String> map= new LinkedMultiValueMap<String, String>();
		map.add("code", code);
//		map.add("redirect_uri", "http://localhost:4200/loading");
		map.add("client_id", client_id);
		map.add("client_secret", client_secret);
		map.add("grant_type", "authorization_code");
		
		HttpEntity<MultiValueMap<String, String>> request = new HttpEntity<MultiValueMap<String, String>>(map, headers);
		ResponseEntity<String> result = restTemplate.postForEntity( url, request , String.class );
		// If login fails, throw exception
		 if (!result.getStatusCode().is2xxSuccessful()) {
				throw new BadRequestException("Google API connection error");
		 }
		 // Handle the response body -- we need to get the token out of it.
        String resultBody = result.getBody();
        GoogleDto googleResponse;
        try {
	        ObjectMapper objectMapper = new ObjectMapper();
	        googleResponse = objectMapper.readValue(resultBody, new TypeReference<GoogleDto>(){});
		} catch (IOException e) {
			e.printStackTrace();
			throw new BadRequestException("Mapping problem");
		}
        System.out.println(googleResponse);
        if (googleResponse.getAccess_token() == null ) {
        	throw new BadRequestException("Login Failed!");
        }
        
        // Now we have the token, we can construct the response
        // For simplicity and in the interest of time, this will be created as a concatenated string.
//         POST TO:
//"        https://www.googleapis.com/calendar/v3/calendars/calendarId/events
//        "Authorization: Bearer your_auth_token
//        Host: www.googleapis.com
//        Content-Type: multipart/mixed; boundary=batch_foobarbaz
//        Content-Length: total_content_length
        
         String event = "{\"end\": { \"dateTime\": \"" + reservation.getEndTime() + "\"}, "
         		+ "\"start\": { \"dateTime\": \"" + reservation.getStartTime() + "\"}, "
         		+ "\"description\": \" Revature " + reservation.getPurpose().toString().toLowerCase() + " in " + reservation.getResource().getName()
         		+ "}";
         
 		String eventUrl = "https://www.googleapis.com/calendar/v3/calendars/calendarId/events";
		
 		RestTemplate googleRestTemplate = new RestTemplate();
 		
 		HttpHeaders eventHeaders = new HttpHeaders();
 		headers.add("Authorization", "Bearer " + googleResponse.getAccess_token());
 		headers.setContentType(MediaType.APPLICATION_JSON);
 
		HttpEntity<String> googleRequest = new HttpEntity<String>(event, headers);
 		ResponseEntity<String> eventResult = restTemplate.postForEntity( eventUrl, event, String.class );
 		
 		return eventResult.getBody();
	}
	
	class GoogleDto {
		String access_token;
		String id_token;
		String refresh_token;
		String expires_in;
		String token_type;
		public GoogleDto() {
			super();
		}
        ////// Getters and setters
	}
}
`

#### E-mail Service: 
- There is no implementation of documentation for e-mail service. It should not be too complicated. 

#### Feign Client
We had issues starting up the Feign client. Perhaps it was dependencies, perhaps it was just the implementation. No solution or source of the problem was found or documented. Instead of using a Feign client with Hystrix, the Reservation service communications with the Resource service via RestTemplate. <br>
Ideally, we should have a feign client that is protected using Hystrix circuit breaker.

#### Available resources:
 Neither the front end nor the back-end currently check that the user requested a date in the past when searching for available resources or confirming the creating of new reservations.

#### My Reservations page 
 The front end "My Reservation" page does not have a way to handle cancelled reservations. Originally, the back-end was suppose to not return cancelled reservations when the request to users?id={userId} is made. However, it still returns all upcoming reservations. Further, there may be an error in that it displays old reservations rather that only upcoming ones.

Finally, it might not even be possible to distinguish between upcoming or all reservations by a user. The backend was supposed to be able to, but I don't think that parameter works.

#### Active route
The route guard works mostly as expected, but if you refresh a page while logged in, you will be routed back to the associate home page. This is because the check function located on user service routes the user to error if they are not logged in (and they technically are not logged in when the page first loads). Then when the app.component.ts file is notified a user is logged it, it opens up the app-router, which is now on the error page, and the error page then checks if the user is logged in. If the user is logged it, they are sent to the home page. If they are not logged in, they are shown the app-login component (in the error.html), which on initialization routes logged in users to the home page.


#### Front-end Testing:
We had been getting a problem with tests passing. This was caused by the Services not being imported into the test bed of the component. The confirmCreate component still fails the "it should create" test. 

#### Slack API:
Slack requires the back-end to know the client_id, code, and redirect_URI. The back-end is currently set up for localhost:4200/loading as the callback URI, and no environment variables are set to easily change the location. This will need to be manually updated or replaced with environment variables.

The login token should probably be encrypted.