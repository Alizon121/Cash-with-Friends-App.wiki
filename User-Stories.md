# User Stories
## Users
### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    - When I'm on the /signup page:

        - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.

        - I would like the website to log me in upon successful completion of the sign-up form.

        - So that I can seamlessly access the site's functionality.

    - When I enter invalid data on the sign-up form:

        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

        - So that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

- When I'm on the /login page:

    - I would like to be able to enter my email and password on a clearly laid out form.

    - I would like the website to log me in upon successful completion of the log-in form.

    - So that I can seamlessly access the site's functionality.

- When I enter invalid data on the log-in form:

    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

    - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

- When I'm on either the /signup or /login pages:

    - I can click on a Demo User button to log me in and allow me access as a normal user.

    - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.

- While on any page of the site:

    - I can log out of my account and be redirected to a home or login page.

    - So that I can easily log out to keep my information secure.

## Expenses
### Create Expenses

- As a logged-in user, I want to be able to create a new expense and split it with other users.

- When I'm on the /new-expense page:

    - I can enter the expense details (description, amount, participants).

    - I can submit the form to create the expense and notify the participants.

    - So that we can keep track of shared expenses.

### View Expenses

- As a logged-in user, I want to be able to view all of my pending and settled expenses.

- When I'm on the /expenses page:

    - I can see a list of all my expenses with details like description, amount, status (pending/settled), and participants.

    - So that I can easily manage and keep track of my expenses.

### Update Expenses

- As a logged-in user, I want to be able to update expenses I created.

- When I'm on the /expenses/:id/edit page:

    - I can modify the details of the expense (description, amount, participants).

    - I can submit the form to save the changes.

    - So that I can correct any mistakes or update the expense as needed.

### Delete Expenses

- As a logged-in user, I want to be able to delete expenses if they have not been settled.

- When I'm on the /expenses or /expenses/:id page:

    - I can click a "Delete" button to remove the expense.

    - So that I can manage and clean up my expenses list.

## Comments
### Create Comments

- As a logged-in user, I want to be able to create new comments on expenses I am a part of.

- When I'm on the /expenses/:id page:

    - I can write and submit a comment.

    - So that I can communicate with other participants about the expense.

## Friends
### View Friends

- As a logged-in user, I want to be able to view all of my friends.

- When I'm on the /friends page:

    - I can see a list of all my friends with details like name and email.

    - So that I can manage my friends list.

### Add Friends

- As a logged-in user, I want to be able to add new friends.

- When I'm on the /friends page:

    - I can enter the details of the new friend (name, email).

    - I can submit the form to add the friend to my list.

    - So that I can easily connect with new people.

### Remove Friends

- As a logged-in user, I want to be able to remove friends.

- When I'm on the /friends page:

    - I can click a "Remove" button next to a friend's name to delete them from my list.

    - So that I can manage and clean up my friends list.