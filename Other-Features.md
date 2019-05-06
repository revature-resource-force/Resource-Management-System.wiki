### Back-end
#### Campuses and buildings
- Consideration : Revature is expanding rapidly. This tool should be useful at locations beyond USF. 

- Campuses and buildings are saved in the database for this reason. Back-end functionality exists for the creation and managing of campuses, buildings, and resources. However, there is no front-end implementation

### Front-end
#### Resource form: 
The Resource form is actually one of the more complicated single components. 

The DTO is used to transfer information about which buildings or campuses to include in the search. It is converted to a reservation by inputting it as a parameter in a method on the Reservation object. This extracts the necessary data.

#### navbar.ts
The layout should only show the menu if all the links can't fit on the top bar. It goes into list-mode even on tablet-sized screens, however.

#### app.Component.ts:
Upon initial loading, it checks if there is a token in local storage. If so, it will stop the routes from loading while it sends a request to the server to confirm the token and display "loading". Note that iteration 3 implemented their own versions of web tokens which is just a random number between 1 and 10,000. If there is no token, the routes are displayed as usual.

It would look better if there was a progress bar or spinner, but we didn't have the time to get that running.

#### User Service : 
If you are going to change the current user, use the nextCurrentUser(user) method. This will allow components that subscribe to changes in the current user to update. Also, if the user logs out, we use: this.nextCurrentUser(undefined);
To remove the information about the current user from application session memory. 


#### "Remember me" feature.
 Remember Me feature added last-minute, so it may have unchecked bugs. <br> 
Problem : This became an issue when we were considering the flow of data when connecting the Google Calendar API. We wanted the users to have a button available after a reservation was created that said "Add to your google calendar". This would change the page to the google login screen, and return a code to the callback URI. However, once a user navigated away from the first implementation of closes the window, they will need to log in again. <br>

We don't have a User Service, but we have a user controller in the Reservation service so as to not clutter the reservation controller with more methods and so it will be easier to change later.
<br>
This feature solves two problems : One, of course, returning users, and also retrieving emails attached to reservations. You can get the user ID from the reservation, then look up the email from the last login table.
Secondly, it allows for the implementation of the google calendar by saving the user who is logged in.

_Flow Of Data_
Fist Login:
- User signs in
- Back-end confirms login, generates token
- Database stored user id, user email, remember me token, and expiration date (2 weeks from last login)
- Return token along with user object
- Token saved in localstorage

Following Logins:
- app.component.ts checks local storage for token
- If found, sends it to the back end to get user data
- Back-end checks the token matches and the expiration date has not passed.
- Returns user object
- Front end verifies user.