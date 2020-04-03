# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information of purchased tickets and likes
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `events`
* `GET /api/events` - returns list of events
* `GET /api/events/:event_id` - returns an event
* `POST /api/events` - create an event
* `PATCH /api/events/:event_id` - edit an event
* `DELETE /api/events/:event_id` - delete an event

### `bookmarks`
* `POST /api/events/:event_id/bookmarks` - bookmark an event
* `DELETE /api/events/:event_id` - unbookmark an event