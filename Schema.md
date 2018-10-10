# Database Schema

## `users`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`username`|string|not null, indexed, unique
`password`|string|not null, indexed
`password_digest`|string|not null
`session_token`|string|not null, indexed, unique
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `restaurants`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`name` | string | not null
`description`|string|not null
`location`|string|not null, unique
`tables`|integer|not null
`hours_of_operation`|string|not null
`cuisines`|string|not null
`user_id` |integer| not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* user_id references the users table
## `rezzies`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`number_of_guests` |integer| not null
`location`|string|not null
`start_time` |time| not null
`end_time` |time| not null
`restaurant_id` |integer| not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `reviews`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`username` |string| not null
`location` |string| not null
`body`|string|not null
`user_id`|string|not null, indexed, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null
* user_id references the users table.

## `favorites`
Column Name | Data Type | Details
--- | --- | ---
`user_id`|integer|not null, foreign key, indexed
`restaurant_id`|integer|not null, foreign key, indexed
`created_at`|datetime|not null
`updated_at`|datetime|not null

* user_id references the users table
* restaurant_id references the restaurants table