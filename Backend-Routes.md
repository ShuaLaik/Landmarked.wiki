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
- `GET /api/quests/user/:user_id
- `POST /api/quests` - users can create a quest
- `PATCH /api/quests/:id` - users can edit a quest
- `DELETE /api/quests/:id` - users can delete a quest

### `follows`
- `GET /api/follows/user/:followee_id` - returns all followers for a given user 
- `POST /api/follows` - creates a follow (follower and followee ids are sent in data object
- `DELETE /api/follows/:id` - deletes a follow
