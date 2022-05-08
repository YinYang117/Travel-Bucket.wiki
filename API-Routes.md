# Routes 
Travel Bucket uses the following api routes,
each route should be proceeded with '/api'

## User
* /users/ | post | creates a new user
* /users/:id | get | returns User with that id

## Auth
* /auth/ | get | Authenticates a User
* /auth/login | post | Logs in a User
* /auth/logout | get | Logs out a User
* /auth/signup | post | Creates a new user and logs them in
* /auth/unauthorized | get | Returns unauthorized JSON when flask-login authentication fails

## Trips
* /trips/users/:userId | get | returns all trips that a user owns or has been invited into
* /trips/:tripId | get | returns a trip
* /trips/new | post | creates a new trip
* /trips/:tripId | put | edits an existing trip
* /trips/:tripId | delete | deletes a trip
* /trips/:tripId/events | get | gets all events for this trip

## Trip Invites
* /trips/:tripId/users | get | trip owner and all invited users on a trip
* /trips/:tripId/users/:userId | post | adds a user to your trip
* /trips/:tripId/users/:userId | delete | deletes a user from your trip

## Events
* /events/:eventId | get | returns an event
* /events/ | post | creates a new event
* /events/:eventId | put | edits an existing event
* /events/:eventId | delete | deletes an event

## Notes
* /notes/ | post | creates new note
* /notes/:noteId | delete | deletes this note
* /notes/trips/:tripId | get | gets all notes for the trip

## Session
* /session/ | post | logins with credentials and password
* /session/ | delete | logs out the user
* /session/ | get | restores session user

