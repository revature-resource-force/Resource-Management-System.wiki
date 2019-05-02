## User Story 9

## Description
* As a user I can update a reservation.

## Use Cases
1. When a user clicks on an existing reservation, they should be able to edit all of the fields associated with that reservation (e.g. Date, start time, and end time)

2. A user should not be able to reschedule an event into the past

3. If a user reschedules an event that overlaps with an existing event, then the update should fail to go through and the user should be notified that there is already an event for that resource at that specific date and time. The update should not be sent to the database

4. If a user enters a start time that is after the end time, the page should notify the user that the update is invalid. The update should not be sent to the database

## Blockers
TBD

## Out of Scope
TODO

## Acceptance Criteria
* As a User, I should be able to update my own reservations
* As a User, when I update a reservation the new information should show up in my reservation list
* As a User, when I modify a reservation the reservation should be updated in my google calendar


