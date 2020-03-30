# Database Schema

### `users`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first name` | string | not null |
| `last name` | string | not null |
| `password digest` | string | not null |
| `session token` | string | not null, indexed, unique |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |
* users can host many events
* users can also have many registrations or tickets for events
* users can also have many bookmarks for events 

### `events`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `owner_id` | integer | not null, indexed, foreign key |
| `category_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `description` | text | not null |
| `price` | integer | not null |
| `date` | datetime | not null |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |
* events belong to categories, referenced by `category_id`
* events belong to an event creator, referenced by `owner_id`

### `registrations`
| column name | data type | details |
| :--- | :---| :--- |
| `user_id` | integer | not null, primary key |
| `event_id` | integer | not null, primary key |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |
* registrations belong to a user who registered/bought tickets

### `bookmarks`
| column name | data type | details |
| :--- | :---| :--- |
| `user_id` | integer | not null, primary key |
| `event_id` | integer | not null, primary key |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |
* bookmarks belong to a user who bookmarked an event

### `categories`
| column name | data type | details |
| :--- | :---| :--- |
| `id` | integer | not null, primary key |
| `name` | string | not null|
| `created at` | datetime | not null |
| `updated at` | datetime | not null |
* categories have many events