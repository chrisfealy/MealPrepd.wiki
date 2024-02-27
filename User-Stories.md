# User Stories
## Users
### Sign Up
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
     * When I'm on either the /signup or /login pages:
          * I can click on a Demo User button to log me in and allow me access as a normal user.
               * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
     * While on any page of the site:
          * I can log out of my account and be redirected to the home page.
               * So that I can easily log out to keep my information secure.

## 1. Meals
### Creating Meals
* As a logged in user, I want to be able to post a new meal
     * When I'm on the `/meals/new` page:
          * I can upload and submit a new meal.
               * So that I can share meals with other users and add them to food logs.
### Viewing Meals
* As a logged in or logged out user, I want to be able to view meals posted from all users.
     * When I'm on the `/meals` page:
          * I can view the most recently posted Meals.
               * So that I can view a meals from other users.
* As a logged in or logged out user, I want to be able to view a specific meal.
     * When I'm on the `/meals/:id` page:
          * I can view the nutritional information of a meal.
### Updating Meals
* As a logged in user, I want to be able to edit my Meals by clicking an Edit button associated with the Meal anywhere it appears.
     * When I'm on the `/meals`, `/meals/:id`, or `/users/:id/meals` pages:
          * I can click "Edit" to make changes to Meals I have posted.
### Deleting Meals
* As a logged in user, I want to be able to delete my Meal by clicking a Delete button associated with the Meal anywhere it appears.
     * When I'm on the `/meals`, `/meals/:id`, or `/users/:id/meals` pages:
          * I can click "Delete" to permanently delete a Meal I have posted.
## 2. Food Logs (Entries)
### Creating Entries
* As a logged in user, I want to be able to post a food log of what I've eaten.
     * When I'm on the `/home` page:
          * I should be able to click on the "Add Log" button.
          * I can add meals and foods to my Entry
               * So I can track my daily caloric and macronutrient intake.
### Viewing Entries
* As a logged in user, I want to be able to view my Entries for the week.
     * When I'm on the `/foodlogs` page, I can view my past food logs.
          * So I can track what I've eaten throughout the week
### Updating Entries
* As a logged in user, I want to be able to update my food entry.
     * When I'm on the `/foodlogs`, or `/foodlogs/:id` pages:
          * I can click "Edit Log" to make changes to a food entry.
### Deleting Entries
* As a logged in user, I want to be able to delete a food entry by clicking a delete button associated with the Entry.
     * When I'm on the `/foodlogs/:id` page:
          * I can click "Delete Log" to permanently delete an Entry.