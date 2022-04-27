# **User Stories**


## **Users**


### **Sign Up**


* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the /signup page:
     * I want an option to click a login button
        * So that I can switch to login form if I clicked signup on accident.
     * I would like to be able to enter an email, username, and password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality

  * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
       * So that I can try again without needing to refill forms I entered valid data into.

### **Log in**

*  As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login page:
     * I want a button that will switch me to Sign up form
        * So I can switch there easily if I misclicked
     * I would like to be able to enter my email or username and password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality

 * When I enter invalid data on the log-in form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
     * So that I can try again without needing to refill forms I entered valid data into.

### **Log Out**

* As a logged in user, I want to log out via a log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.


### **Demo User**

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a button to log in as the Demo user.
       * So that I can test the site's features and functionality.
 


## **Trips**

### **Read**


* As a user or demo user, when I log in, I should be able to see my trips and/or trips I have been added onto in the home page.
  * So that I can view all the trips I am associated with.
* As a user or demo user, I should be able to select an individual trip to see its details and be redirected to that trip detail page.
  * So that I can view the details for a single trip.

* Acceptance Criteria:
 * After login, users should be redirected to their home page which has a list of their trips.
 * The list of trips should be easy to read and tell apart from each other
 * Trips that the users created themselves should look a bit different from trips that the users have been added onto.
 * The individual trips displayed should be clickable, thus allowing the user to view the trip details.

### **Create**


* As a logged in user I should be able to add a new trip from the home page.
  * So that I can create a new trip to plan.

* Acceptance Criteria:
 * On the user’s home page, there should be an ‘Add trip’ button.
 * The ‘Add trip’ button should open a form to create a new trip with all necessary form fields.
 * The form should clearly indicate what information is necessary.
 * If the form is submitted with invalid data, the form should re-render with error messages.
 * If the form is submitted correctly, the modal disappears and the new trip is dynamically added and updated.

### **Update**


* As the owner I should be able to edit a trip.
  * So that I can edit any details on a trip.

* Acceptance Criteria:
  * On the user’s home page & single trip page, there should be an ‘Edit trip’ button on each trip to display an edit trip form.
  * Form should be pre-filled with current trip details.
  * If the form is submitted with invalid data, the form should re-render with error messages.
  * If the form is submitted correctly, the edited changes should update the trip without page refresh.



### **Delete**


* As a logged in user, I can delete my own trips.
  * So that I can remove any trips I own.

* Acceptance Criteria:
  * Trips created by logged in users should display a delete button on the home page and the single trip page.
  * A confirmation of delete modal should pop up when clicking on the delete button.
  * Trips deleted from the home page should be removed from the list without page refresh.
  * Trips deleted from the single trip page should redirect the user to their home page.



## **Events**

* As a logged in User:

### **View**

  * When viewing A single trip, I should be able to see all events within that trip. 
    *  So that I can view all my events for each trip

  * When viewing events for a trip:
    * I want events separated by the dates they occupy on the trip.
    * Multi-day events on a trip appearing as an event on multiple trip days
      * So that I have a clean, daily itinerary

### **Create**

 * I want to create an event for a trip.
    * Selecting an existing trip first, I select a button above the trip dates, or within a date in the trip
    * I add details for my event in a modal, including a trip title, description, and at least one image
    * Selecting valid dates that are within the trip date boundaries
      *  So that I can fill my trip up with fun stuff. 
      * And I can see it dynamically update with the new event on the trip

### **Edit**

 * I want to edit my own events
   * Selecting a specific event to get the edit options to appear
   * I can then change any details for that event
   * And save my changes or discard my changes
   * And see those changes update on my event dynamically without refresh
   * Changes to a multi-day event update all their references
      * So that I can change my events whenever I want

### **Delete**


* I want to delete my own events
  *  Select a specific event to get the delete option to appear
  *  Select the delete option
  *  And confirming my choice on a 'Are you sure?' confirm modal
     * So that I can remove my events I no longer want on any trip I am in 
     * And not delete them by accidentally clicking the wrong button

* When a **trip** gets edited, and the dates changed, and an event is no longer on a valid trip date
  *  I want that event to not disappear.
  *  The event should be highlighted to draw attention, moved to the bottom of the trip days (or in the case of a multi-day event it  remains on all valid days and highlight each instance) with an error-like message to inform me that the dates for that event are no longer completely valid for this trip
     * So that I easily edit that event date without entering all the event details again.

## **Notes**

### **Create**
* As a logged-in user on the TravelBucket website I would like to post notes
  * So I can write details pertaining to my trip for specific days
*Acceptance Criteria: 
  * A button should exist on the individual trip page which allows a user to post a note. 
  * Once the user clicks on the button, a form will pop up to ask the user to write any notes that they want. 
A submit button will be present on the form in order for the user to submit their notes. 
If all of the required fields are filled out, then the notes will be created.
If any of the fields are invalid, then an error message will pop up to notify the user to correct the necessary fields. 
The submitted notes will show up on the individual trip page.
	
	View Notes
	As a logged-in user, I can view my notes by clicking on the individual trip page and scrolling to the day that I wrote the notes on. 
So I can look at my notes

	Acceptance Criteria:
Clicking on a trip on the homepage would redirect the user to an individual trip page which would display all the notes written by the user.
 
	Updating the Notes
	A logged-in user can edit their notes
So I can correct any mistakes or add onto my previous notes. 
	Acceptance Criteria:
There is an edit button on the individual trip page which allows the user to update their notes through a form that will pop up. 
If a user is not the owner of the notes, then the edit button will not show up. 
The owner of the notes can edit their notes. 
If the edits are invalid or empty, then an error message will pop up notifying the user to complete their notes correctly. 
Once the edit form is completed, the updated notes will show up on the individual trip page. 
	Deleting Notes
		As a logged in user, I can delete any notes that I own
So I can remove notes that are no longer needed.
	Acceptance Criteria:
There is a delete button for notes on the individual trips page that will allow the user to delete their notes.
If a user is not the owner of the notes, then the delete button will not show up. 
Once the delete button is pressed, the note will be removed from the individual pet page. 



