````In order to use the Google Calendar API in Java, it is necessary to have these maven dependencies included within the pom.xml file.

*              <dependency>
                  	<groupId>com.google.apis</groupId>
                  	<artifactId>google-api-services-calendar</artifactId>
                  	<version>v3-rev260-1.23.0</version>
           	</dependency>
*           	<dependency>
                  	<groupId>com.google.http-client</groupId>
                  	<artifactId>google-http-client-jackson2</artifactId>
                  	<version>${project.http.version}</version>
           	</dependency>
*           	<dependency>
                  	<groupId>com.google.oauth-client</groupId>
                  	<artifactId>google-oauth-client-jetty</artifactId>
                  	<version>${project.oauth.version}</version>
           	</dependency>
*           	<dependency>
                  	<groupId>com.fasterxml.jackson.core</groupId>
                  	<artifactId>jackson-core</artifactId>
                  	<version>2.5.2</version>
           	</dependency>
*           	<dependency>
                  	<groupId>org.mortbay.jetty</groupId>
                  	<artifactId>jetty</artifactId>
                 	<version>6.1.5</version>
                </dependency>
*              <dependency>
                  	<groupId>org.json</groupId>
                  	<artifactId>json</artifactId>
                  	<version>20180813</version>
                </dependency>

The following imports are necessary for the calendar to initially build within our application:

* import org.json.JSONObject;
* import java.io.ByteArrayInputStream;
* import java.io.IOException;
* import java.io.InputStream;
* import java.io.InputStreamReader;

In order to implement the Google Calendar API, it is necessary for us to utilize the credentials of the Google account that is the hub of the Calendar. We have established this through the use of environmental variables.

* GOOGLECALENDAR_USER
* GOOGLECALENDAR_PASSWORD

The information will be stored within these variables and leveraged within our application to get access to the Google Calendar.

The buildCalendar() method will actually gather the calendar from the Google Calendar API and allow us to manipulate it within Java using the command line.

The authorize() method is used within the buildCalendar() method to parse our environment variables into a Google client object to check for verification that our application meets and is connected to the correct Google calendar.

Finally, our calendar is called for use by the showCalendar() method that is called at the end of our buildCalendar() method.

`@Component`
`@Profile(“local”)`
`class LocalCalendarService implements CalendarService {`
`//Grabs the user’s environment variables`
`private static Map<String, String> env = System.getenv();`
  
	`// Stores the client id`
  	`private static String client_id = env.get("GOOGLECALENDAR_USER");`

	`// Stores the client secret`
  	`private static String client_secret = env.get("GOOGLECALENDAR_PASSWORD");`
  
	`// Converts the client id and secret into a JSON object`
  	`private static String client_secrets = new JSONObject()`
      `.put("installed", new JSONObject()`
          `.put("client_id", client_id)`
          `.put("client_secret", client_secret)).toString();`
  
	`// Converts the JSON Object into an InputStream`
`private static InputStream client_json = new ByteArrayInputStream(client_secrets.getBytes());`
	`/**`
`* Be sure to specify the name of your application. If the application name is {@code null} or`
`* blank, the application will log a warning. Suggested format is "MyCompany-ProductName/1.0".`
 	  `*/`
  	`private static final String APPLICATION_NAME = "";`

  	`/** Directory to store user credentials. */`
  	`private static final java.io.File DATA_STORE_DIR =`
     	 `new java.io.File(System.getProperty("user.home"), ".store/calendar");`

  	`/**`
`* Global instance of the {@link DataStoreFactory}. The best practice is to make it a single`
   	`* globally shared instance across your application.`
   	`*/`
 	 `private static FileDataStoreFactory dataStoreFactory;`
  
  	`/** Global instance of the HTTP transport. */`
  	`private static HttpTransport httpTransport;`

  	`/** Global instance of the JSON factory. */`
`private static final JsonFactory JSON_FACTORY = JacksonFactory.getDefaultInstance();`

`private static com.google.api.services.calendar.Calendar client;`
`/** Authorizes the installed application to access user's protected data. */`
  	`private static Credential authorize() throws Exception {`
    	`// load client secrets`
    	`GoogleClientSecrets clientSecrets = GoogleClientSecrets.load(JSON_FACTORY,`
        `new InputStreamReader(client_json));`
   
    	`// set up authorization code flow`
    	`GoogleAuthorizationCodeFlow flow = new GoogleAuthorizationCodeFlow.Builder(`
        `httpTransport, JSON_FACTORY, clientSecrets,`
        `Collections.singleton(CalendarScopes.CALENDAR)).setDataStoreFactory(dataStoreFactory)`
        `.build();`
    `// authorize`
`return new AuthorizationCodeInstalledApp(flow, new LocalServerReceiver()).authorize("user");`
  `}`
`//Builds the Calendar`
`public static void buildCalendar(){`
	`// initialize the transport`
      `httpTransport = GoogleNetHttpTransport.newTrustedTransport();`

      `// initialize the data store factory`
      `dataStoreFactory = new FileDataStoreFactory(DATA_STORE_DIR);`

      `// authorization`
      `Credential credential = authorize();`

      `// set up global Calendar instance`
      `client = new com.google.api.services.calendar.Calendar.Builder(`
          `httpTransport, JSON_FACTORY, credential).setApplicationName(APPLICATION_NAME).build();`
      
      `showCalendars();`
`}`
	`private static void showCalendars() throws IOException {`
    	
    	`CalendarList feed = client.calendarList().list().execute();`
    	
  		`}`
`}`
