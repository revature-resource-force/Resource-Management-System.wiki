## User Story 6 

## Description
As an admin i can reschedule a reservation

## Use Cases
1. When an admin views their home page, they can select a reservation from a list of all reservations in the database. They should see the details for that reservation (e.g. Date, start time, and end time). All of these fields can be modified

2. A Admin should not be able to reschedule an event into the past

3. If a Admin reschedules an event that overlaps with an existing event, then the update should fail to go through and the user should be notified that there is already an event for that resource at that specific date and time. The update should not be sent to the database

4. If a Admin enters a start time that is after the end time, the page should notify the user that the update is invalid. The update should not be sent to the database

## Blockers
TBD

## Out of Scope
TODO

## Acceptance Criteria
* As a Admin, I should be able to update all reservations
* As a Admin, when I update a reservation the new information should show up in the reservation list
* As a Admin, when I reschedule a reservation the user should be notified that their reservation has been changed
* When an admin modifies a reservation the reservation should be updated in the users google calendar