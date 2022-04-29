# Routes 
Travel Bucket uses the following api routes,
each route should be proceeded with '/api'

## User
* /users/ : post : creates a new user

## Trips
* /trips/:tripId | get | returns a trip
* /trips/new | post | creates a new trip
* /trips/:tripId | put | edits an existing trip
* /trips/:tripId | delete | deletes a trip
* /trips/:tripId/events | get | gets all events relating to a trip

## Events
* /events/:eventId | get | returns a event
* /events/new | post | creates a new event
* /events/:eventId | put | edits an existing event
* /events/:eventId | delete | deletes a event

## Notes
* /notes/ | get | gets all discussions
* /notes/product/:productId | get | gets all discussions for a specific product
* /notes/user/:userId | get | gets all discussions for a specific user
* /notes/new | post | creates new discussion
* /notes/:noteId| put | submit edits to an existing discussion at this id
* /notes/:noteId | delete | deletes discussion at this id 

## Trip Invites
* /trips/:tripId

## Session
* /session/ | post | login with credentials and password
* /session/ | delete | log out the user
* /session/ | get | restore session user

