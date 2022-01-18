# Backend Routes

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users/register` - sign up a new user, returns current user information (the new user)
- `PATCH /api/users/login` - logs in a user
- `DELETE /api/users/current` 

### `entries`
- `GET /api/entries/user/:user_id` - returns all entries for a given user
- `GET /api/entries/location/:location_id` - returns all entries for a given location
- `POST /api/entries` - creates a new entry (belongs to user)
- `PATCH /api/entries/:entry_id` - edits a particular entry, returns that entry's new information
- `DELETE /api/entries/:id` - deletes an entry

### `quests` 
- `GET /api/quests/location/:location_id`

### `followers`
- `GET /api/followers/user/:user_id` - returns all followers for a given user 
- `POST /api/followers` - adds a follower to the current users followed list
