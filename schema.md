# Database Schema

### `users`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* users can host many events
* users can also have many registrations for events
* users can also have many bookmarks for events 

### `events`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `owner_id` | integer | not null, indexed, foreign key |
| `category` | string | not null |
| `title` | string | not null |
| `description` | text | not null |
| `start_date` | datetime | not null |
| `end_date` | datetime | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* events belong to an event creator, referenced by `owner_id`

### `registrations`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `event_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* registrations belong to a user who registered for an event

### `bookmarks`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `event_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* bookmarks belong to a user who bookmarked an event