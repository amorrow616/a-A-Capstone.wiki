# Database Schema and Backend Routes
## Database Schema
![Screenshot 2023-09-06 153207](https://github.com/amorrow616/a-A-Capstone/assets/122557474/04e184be-113b-46fa-9876-a8ce0fe89489)
## Backend Routes
### Users
`GET /api/users/:id`
* Returns the information for one user.
### Sessions
`GET /api/auth/`
* Returns the information for the logged in user  

`POST /api/auth/signup`
* Signs a new user up  

`POST /api/auth/login`
* Logs in a user  

`DELETE /api/auth/`
* Logs out a user  

### Avatars
`GET /api/avatar`
* Returns the avatar information for the logged in user  

`POST /api/avatar`
* Creates a new avatar  

`PUT /api/avatar/:id`
* Updates the avatar  

`DELETE /api/avatar/:id`
* Deletes the avatar

### Habits
`GET /api/habits`
* Returns the habits information for the logged in user  

`POST /api/habits`
* Creates a new habit  

`PUT /api/habit/:id`
* Updates the habit  

`DELETE /api/habit/:id`
* Deletes the habit

### Dailies
`GET /api/dailies`
* Returns the dailies information for the logged in user  

`POST /api/dailies`
* Creates a new daily 

`PUT /api/daily/:id`
* Updates the daily 

`DELETE /api/daily/:id`
* Deletes the daily

### To-Do's
`GET /api/todos`
* Returns the to-do information for the logged in user  

`POST /api/todos`
* Creates a new to-do 

`PUT /api/todo/:id`
* Updates the todo

`DELETE /api/todo/:id`
* Deletes the todo
