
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

As a logged in User:

### **View**


* When I log in, I should be able to see my trips and/or trips I have been added onto in the home page.
  * So that I can view all the trips I am associated with.
* As a user or demo user, I should be able to select an individual trip to see its details and be redirected to that trip detail page.
  * So that I can view the details for a single trip.

* Acceptance Criteria:
  * After login, users should be redirected to their home page which has a list of their trips.
  * The list of trips should be easy to read and tell apart from each other
  * Trips that the users created themselves should look a bit different from trips that the users have been added onto.
  * The individual trips displayed should be clickable, thus allowing the user to view the trip details.


### **Create**


* I should be able to add a new trip from the home page.
  * So that I can create a new trip to plan.

* Acceptance Criteria:
  *  On the user’s home page, there should be an ‘Add trip’ button.
  *  The ‘Add trip’ button should open a form to create a new trip with all necessary form fields.
  *  The form should clearly indicate what information is necessary.
  *  If the form is submitted with invalid data, the form should re-render with error messages.
  *  If the form is submitted correctly, the modal disappears and the new trip is dynamically added and updated.

### **Update**


* As the owner I should be able to edit a trip.
  * So that I can edit any details on a trip.

* Acceptance Criteria:
  * On the user’s home page & single trip page, there should be an ‘Edit trip’ button on each trip to display an edit trip form.
  * Form should be pre-filled with current trip details.
  * If the form is submitted with invalid data, the form should re-render with error messages.
  * If the form is submitted correctly, the edited changes should update the trip without page refresh.



### **Delete**


* I can delete my own trips.
  * So that I can remove any trips I own.

* Acceptance Criteria:
  * Trips created by logged in users should display a delete button on the home page and the single trip page.
  * A confirmation of delete modal should pop up when clicking on the delete button.
  * Trips deleted from the home page should be removed from the list without page refresh.
  * Trips deleted from the single trip page should redirect the user to their home page.



## **Events**

As a logged in User:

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

### **Update**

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

As a logged in User:

### **View**

* I can view my notes by clicking on the individual trip page and scrolling to the day that I wrote the notes on. 
  * So I can look at my notes

* Acceptance Criteria:
  * An individual trip page should display all the notes written for that trip and its days.
 

### **Create**
* On the TravelBucket website I would like to post notes
  * So I can write details pertaining to my trip for specific days

* Acceptance Criteria: 
  * A button on the trip page, and each day of the trip, allows a user to post a note. 
    * Clicking the button, a form will pop up to ask the user to write a note. 
    * A submit button on the form allows the user to submit their note.
      * If its a valid note, the note will be created.
      * If any of the fields are invalid, then an error message will pop up to notify the user to correct the necessary fields. 
    * The submitted note will show up on the individual trip page.
	

### **Update**
* I can edit my own notes
  * So I can correct any mistakes or add onto my previous notes. 

* Acceptance Criteria:
  * If the user is the owner of a note, there will be an edit button which allows the user to update that note through a form that will pop up. 
  * If a user is not the owner of the note then the edit button will not show up. 
  * If the edits are empty or invalid, then an error message will pop up notifying the user to complete their notes correctly. 
  * Once the edit form is completed and submitted successfully, the note will update automatically. 
	
### **Delete**
* I can delete any notes that I own
  * So I can remove notes that are no longer needed.

* Acceptance Criteria:
  * If a user is the owner, there will be a delete button for each note they own on the trip page.
  * If a user is not the owner of the note, then the delete button will not show up. 
  * Once the delete button is pressed, a confirmation modal will pop to ask for confirmation, then the note will be removed. 


## **Sharing Trips**

### **Add Other Users to edit an existing trip**

* When I'm on the /trip/:tripId page:
  *  As a trip owner, I am able to share the edit privilege on my trip by adding other users through typing their username or email
     *  So that I can invite and share my trip access for other users to view the trip and edit events
  *  As a trip owner, I am also able to remove other added users from this trip. 
     *  So that I have the privilege to manage the trip with other added users as the trip owner 



