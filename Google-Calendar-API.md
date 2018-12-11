In order to use the Google Calendar API in Java, it is necessary to have these maven dependencies included within the pom.xml file.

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
