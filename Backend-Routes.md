## API Endpoints

### `users`
* `POST /api/users` -sign up
* `GET /api/users` -returns list of users
* `GET /api/users/:id` -returns specific user
* `PATCH /api/users/:id` -update user

### `session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### `habits`
* `POST /api/habits` -add a habit
* `GET /api/habits/:id` -returns a specific habit
* `PATCH /api/habits/:id` -update a specific habit
* `GET /api/habits/users/:id` -returns a list of habits for a specific user 
