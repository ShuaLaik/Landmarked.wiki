#### Frontend Routes

## `users`

- `get` /users/current - returns current user
- `post` /users/register - registers a new user and logs them in
- `post` /users/login - logs in an existing user

## `entries`

- `get` /entry/location/user/:user_id - gets all entries by user id
- `get` /entry/location/location/:location_id - gets all entries by location
- `post` /entry/ - creates a new entry
- `patch` /:entry_id - Edits an Entry
- `delete` /:entry_id - Deletes an Entry

## `follows`

- `get` /follow/:user_id - Gets all users followed by the user_id passed in
- `get` /follow/followers/:user_id - gets all followers of the user_id passed in
- `post` /follow/:user_id - the user_id passed in creates a follow for the id in the object


