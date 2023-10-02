# User Stories

## Users

### Sign-up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Posts.
      * So that I can easily log out to keep my information secure.

## Venues

### Create a Venue

* As a logged in user, I want to be able to create a new Venue.
  * While I am on the `/new-venue` page:
   * I can create a new venue that can have beers added to it
    * So that I may share my beer with the world

### Viewing Venues

* As a logged in or logged out user, I want to be able to view a selection of the venues.
  * When I am on the `/venues` page:
    * I can view the different venues
      * So I can find my next favorite brewery!
* As a logged in or logged out user, I want to be able to view the details about a specific venue
  * When I am on the `/venues/:id` page:
   * I can view the detail of the venue along with the beers made by that venue
     * So I know what beers I can find at this venue

### Updating Venues

* As a logged in user, I want to be able to edit my venues by clicking the edit button associated with it.
  * When I am on the `/venues/:id` page:
    * I can click on the edit button to make permanent changes to the venue details
      * So I can fix any mistakes about my brewery

### Deleting Venues

* As a logged in user, I want to be able to delete my venues by clicking the delete button associated with it.
  * When I am on the `/venues/:id` page:
    * I can click on the delete button to permanently remove a venue
      * So I can get rid of a venue that no longer exists

## Beers

### Creating a Beer

* As a logged in user, I want to be able to add a new beer to an existing venue.
  * When I am on the `/venues/:id` page:
    * I can click on the new beer button to add a beer to the venue
      * So I can build a drink list for my venue

### Viewing Beers

* As a logged in or logged out user, I want to be able to view the beers available at a venue.
  * When I am on the `/venues/:id/beers` page:
   * I can view a list of all the beers that are at that venue
     * So I know what type of beers to expect when I visit that brewery

### Updating Beers

* As a logged in user, I want to be able to make changes to the details of a beer.
  * When I am on the `/beers/:id` page:
    * I can make permanent changes to a specific beer
      * So I can make sure that the beer details are correct

### Deleting Beers

* As a logged in user, I want to be able to remove a beer from a venue.
  * When I am on the `/beers/:id` page:
    * I can permanently remove a beer from a venue
      * So I can remove a beer that is no longer available