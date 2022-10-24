**User Authentication:**

_Sign Up_
- As a new user on the site, I want to be able to sign up to become a user on the site. 
- When I'm on the /signup page:
  - I would like to enter my information on the website's sign up form and choose a username and password.
  - This is to access the site's full functionality as an authenticated user
- When I enter bad data during sign-up:
  - I would like the site to alert me of which fields contained errors/incorrect data.
  - I would like the site to keep my data (except passwords) so that I may re-enter valid data.

_Log-in_
- I want to be able to log into the site via credentials created on the sign up page via a log-in form.
 - When I'm on the /login page:
   - I would like to enter my credentials on a login form.
   - I would like to be redirected to the splash page upon successful log in.
- When I enter invalid data (incorrect password, unregistered email) on the log-up form:
  - I would like the site to alert me of which fields contained errors/invalid data.
  - I would like the errors to dynamically disappear as correct information is entered.

_Demo User_
- As a new user on the site, I would like a button to simulate the sign up process and allow the user to view the functionality and features of the site without registering an account.

_Log Out_
- As an authenticated user, I want to have the ability to log-out of my account using a button in the menu on the navigation bar.

**Events:**

_Create Event:_

- As a logged in user, I want to be able to create a new event on EventBass for other users to see. Information such as Event name/location/date/website will be available for users to view.

_View Event:_

- While on the /events/event_id page, I want to be able to see an Event's details and comments on the event page. I want to see the date, location, description, and other pertinent details of the event.

_Update Event:_

- As the Event Owner, I want to be able to update the Event's information such as the event name/dates/times/website/location.
- Only a user who owns the event will see the update functionality on the /events/event_id page.

_Delete Event:_

- As the Event Owner, I want to be able to delete the Event from the website from the /event/event_id page.
- Only a user who owns the event will see the delete functionality on the /event/event_id page.

**Comments:**

_Create Comment:_
- As an authenticated user, I want to be able to post a comment on another User's Event.
- While on the /events/event_id page, I want to be able to leave a comment about the Event.

_Viewing Comments:_
- Any user (logged in or unauthenticated) can view an Event's comments on the /events/event_id aka the event details page. 

_Updating Comments:_
- As the author of a comment, I want to be able to update my comment on an event from the /events/event_id page. 
- As a user who did not write the review, I want to hide the update form. 

_Deleting Comments:_
- As the author of a comment, I want to be able to delete my comment of an Event from the /events/event_id page 
- As a user who did not write the comment, I want to hide the delete functionality. 
