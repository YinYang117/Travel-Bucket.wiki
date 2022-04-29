User Front End Routes:

"/"

App Main Splash Page. This is what every user will likely see on their first, and every subsequent visit before logging in or signing up.
On this page there will be splash art that creates a visual journey on how to use the app once you've signed in.
<br>
<br>
<br>
"/:userId"

Main page once a user has logged in. This route will show the user a list of all their trips they've made or been invited into.
Also on this page, there will be options to create a new trip or select one of their existing trips.
<br>
<br>
<br>
"/:userId/:tripId"

This page lays out the details for an individual trip. Users can see how long the trip details like the title, main location, description, length of the trip divided into days, events on each day, notes for the trip, and notes on each day of the trip that any invited user for this trip has created.
All actions, such as changing trip details, creating new events, adding notes, or editing / deleting events and notes will take place on the same page and automatically display those updates.