# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
     * When I'm on the /signup page:
          * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
          * I would like the website to log me in upon successful completion of the sign-up form.
     * When I enter invalid data on the sign-up form:
          * I would like the website to inform me of the validations I fail to pass as I am typing into the fields with the signup submit button disabled until all requirements are met.
          * So that I do not need to try again after submission as any errors have already been caught.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
     * When I'm on the /login page:
          * I would like to be able to enter my email or username and password on a clearly laid out form.
          * I would like the website to log me in upon successful completion of the lob-up form.
     * When I enter invalid data on the log-up form:
          * I would like the website to inform me of the validations I fail to pass as I am typing into the fields with the signup submit button disabled until all requirements are met.
          * So that I do not need to try again after submission as any errors have already been caught.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on the /login page to allow me to visit the site as a guest without signing up or logging in.
     * When I'm on the /login page:
          * I can click on a Demo User button to log me in and allow me access as a normal user.
          * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the dropdown user profile menu.
     * While on any page of the site:
          * I can log out of my account and be redirected to the home page.
          * So that I can easily log out to keep my information secure.
## 1. User Avatars
### Create Avatar
* As a logged in user, I want to be able to create an avatar.
     * When I'm first logged in:
          * I am directed to a modal to create my avatar.
          * So that I decide on a hair color, hair style, eye color, shirt color, and background color.
### Viewing Avatar
* As a logged in user, I want to be able to view my avatar in the upper lefthand corner of the tasks screen.
     * When I'm on the /tasks page:
          * I can see the avatar that I created in the upper lefthand corner.
          * As a logged out user, I will not be able to view an avatar since they are linked to accounts.
### Updating Avatar
* As a logged in user, I want to be able to edit my avatar by clicking on the avatar in the upper lefthand corner.
     * When I'm on the /tasks, /inventory, /shops, or /challenges pages:
          * I can click on my avatar in the upper lefthand corner to edit it.
          * So that I can change the style of my avatar whenever I want.
### Deleting Avatar
* As a logged in user, I want to be able to delete my avatar by clicking on the avatar icon, then clicking the delete button.
     * When I'm on the /tasks, /inventory, /shops, or /challenges pages:
          * I can click on the avatar, then "Delete" to permanently delete the avatar I created (it is replaced with a sad face).
          * Once the avatar is deleted, there is a button to create a new avatar.
## 2. Habits
### Create Habits
* As a logged in user, I want to be able to create habits.
     * When I'm on the /tasks page:
          * I can click on "add task" over on the right hand side of the page, which opens a dropdown modal so that I can choose to create the habit.
          * When the habit is created, it should show up under the "habits" column without needing to refresh the page.
### Viewing Habits
* As a logged in user, I want to be able to see a list of my current habits.
     * When I'm on the /tasks page:
          * I can see the habits column over on the left hand side.
          * As a logged out user, I will not be able to view habits since they are linked to accounts.
### Updating Habits
* As a logged in user, I want to be able to edit my habits by clicking on the habit under the "habits" column.
     * When I'm on the /tasks page:
          * I can click on my habit under the "habits" column to edit it.
          * Clicking on the habit opens a modal with the same form as creating the habit, with the fields pre-filled.
### Deleting Habits
* As a logged in user, I want to be able to delete my habits by clicking on the habit, then clicking the delete button at the bottom of the modal.
     * When I'm on the /tasks page:
          * I can click on the habit which will open the edit habit modal, which has "delete this habit" at the bottom center.
          * Clicking on "delete this habit" will open a confirmation modal, where you can confirm or reconsider the deletion.
## 3. Dailies
### Create Daily
* As a logged in user, I want to be able to create dailies.
     * When I'm on the /tasks page:
          * I can click on "add task" over on the right hand side of the page, which opens a dropdown modal so that I can choose to create the daily.
          * When the daily is created, it should show up under the "dailies" column without needing to refresh the page.
          * The daily can include a checklist that can be ticked off as those tasks are completed.
### Viewing Dailies
* As a logged in user, I want to be able to see a list of my current dailies.
     * When I'm on the /tasks page:
          * I can see the dailies column directly to the right of the habits column.
          * As a logged out user, I will not be able to view dailies since they are linked to accounts.
### Updating Dailies
* As a logged in user, I want to be able to edit my dailies by clicking on the daily under the "dailies" column.
     * When I'm on the /tasks page:
          * I can click on my daily under the "dailies" column to edit it.
          * Clicking on the daily opens a modal with the same form as creating the daily, with the fields pre-filled.
          * The daily should update without needing to refresh the page.
### Deleting Dailies
* As a logged in user, I want to be able to delete my dailies by clicking on the daily, then clicking the delete button at the bottom of the modal.
     * When I'm on the /tasks page:
          * I can click on the daily which will open the edit daily modal, which has "delete this daily" at the bottom center.
          * Clicking on "delete this daily" will open a confirmation modal, where you can confirm or reconsider the deletion.
## 4. To-do's
### Create To-do's
* As a logged in user, I want to be able to create to-dos.
     * When I'm on the /tasks page:
          * I can click on "add task" over on the right hand side of the page, which opens a dropdown modal so that I can choose to create the to-do.
          * When the to-do is created, it should show up under the "to do's" column without needing to refresh the page.
          * The to-do can include a checklist that can be ticked off as those tasks are completed, as well as a due date.
### Viewing To-Do's
* As a logged in user, I want to be able to see a list of my current to-do's.
     * When I'm on the /tasks page:
          * I can see the "to do's" column directly to the right of the dailies column.
          * As a logged out user, I will not be able to view to-do's since they are linked to accounts.
### Updating To-Do's
* As a logged in user, I want to be able to edit my to-do's by clicking on the to-do under the "to do's" column.
     * When I'm on the /tasks page:
          * I can click on my to-do under the "to do's" column to edit it.
          * Clicking on the to-do opens a modal with the same form as creating the to-do, with the fields pre-filled.
          * The to-do should update without needing to refresh the page.
### Deleting To-Do's
* As a logged in user, I want to be able to delete my to-do's by clicking on the to-do, then clicking the delete button at the bottom of the modal.
     * When I'm on the /tasks page:
          * I can click on the to-do which will open the edit to-do modal, which has "delete this To Do" at the bottom center.
          * Clicking on "delete this To Do" will open a confirmation modal, where you can confirm or reconsider the deletion.
## Bonus Features
### 5. Drag and Drop
* I should be able to drag and drop items within the same category.
### 6. Level Up
* Logged in users can gain experience by completing tasks.
* I should be able to level up and see my level change.
### 7. Rewards
* Upon earning experience, I can unlock new pieces of gear to wear.
     * The gear should have stats like strength, intellect, constitution, and agility.