## Login

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use session-based auth.

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route

## Signup

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access GoodLaughs**.


### Questions

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo GoodLaughs**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access GoodLaughs without having to go through
the trouble of creating a new account**. Then, a user will be directed to the landing page('/').

### Questions
### Acceptance Criteria


## Logout

As a **logged-in user**, I want to **logout via a link on the profile navigation dropdown**, so that I can **hide my account information to the rest of the users on this device**.

### Questions
### Acceptance Criteria


## See all the Laughs

As a **logged-in user**, I want to **see all the laughs that users have made in GoodLaughs as a list on the homepage**, so that I can **see what other users find it funny**.

### Questions
### Acceptance Criteria


## Create a Laugh

As a **logged-in user**, I want to **create a laugh via a form at the top of the homepage**, so that I can **share with others**.

### Questions
### Acceptance Criteria


## Edit a Laugh

As a **logged-in user**, I want to **be able to edit my own laugh that I created**, so that I can **correct mistakes while posting initially**.

### Questions
### Acceptance Criteria


## Delete a Laugh

As a **logged-in user**, I want to **be able to delete my own laugh**, so that I
can **retract my laughs from the rest of the users so none of the users in
GoodLaughs can see it anymore, including myself**.

### Questions
### Acceptance Criteria


## Bow a Laugh

As a **logged-in user**, I want to **be able to bow to a Laugh**, so that I
can **convey my appreciation for a laugh to all other users**.

### Questions
### Acceptance Criteria


## "Debow" a Laugh

As a **logged-in user**, I want to **be able to remove bow from a laugh**, so that I
can **retract my appreciation for a laugh to all the other users**.

### Questions
### Acceptance Criteria


## See number of bows for a Laugh

As a **logged-in user**, I want to **be able to see the number of bows for a
single Laugh**, so that I can **see how many other users appreciated this laugh**.

### Questions
### Acceptance Criteria

## Rate a Laugh

As a **logged-in user**, I want to **be able to rate a laugh with LOL emojis(😂)**, so that I
can **convey my appreciation for a laugh to all other users**.

### Questions
### Acceptance Criteria

## Edit / Remove a Rate

As a **logged-in user**, I want to **be able to edit and/or remove the number of LOL emojis from a laugh**, so that I
can **correctly reflect my appreciation for a laugh to all the other users**.

### Questions
### Acceptance Criteria

## See average rating for a Laugh

As a **logged-in user**, I want to **be able to see the number of LOL emojis for a single Laugh**, so that I can **see how many other users appreciated this laugh**.

### Questions
### Acceptance Criteria

## Review a Laugh

As a **logged-in user**, I want to **be able to write a review of laughs**, so that I can **interact with a laugh**.
As a **logged-in user**, I want to **be able to leave a comment on other users' reviews**, so that I can **share my take on the user's review**.

### Questions
### Acceptance Criteria

## Edit a Review

As a **logged-in user** I want to **be able to edit a review and show others that I have edited**, so that I can **correctly reflect my review on a laugh**.

### Questions
### Acceptance Criteria

## LaughBox (Derek)

As a **logged-in user**, I want to **be able to store my laughs in various ways**, so that I can **easily find them at a later time**
### Questions
- **When** I store a laugh, do I need to create a LaughBox?
    - You do have the option, however, you will have 3 default LaughBoxes to use.
- **What** are the default LaughBoxes?
    - You will be able to store Laughs in a Liked, Bowed, or Reviewed Laughbox.
- **What** is a LaughBox?
    - A LaughBox is a place to store laughs as a user. Your LaughBox can easily be accessed so you can see all of your saved Laughs.

### Acceptance Criteria

## User Profile Page

As a **logged-in user**, I want to **be able to see all the laughs that I
created**, so that I can **browse through all my laughs I shared with the
other users on GoodLaughs**.

As a **logged-in user**, I want to **be able to see all the laughs for a single
user other than myself**, so that I can **browse through all the thoughts for
the user that I'm interested in knowing more about at the moment**.

### Questions
### Acceptance Criteria
