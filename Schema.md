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

## `projects`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`title`|string|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `comments`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`username` |string| not null
`location` |string| not null
`body`|string|not null
`user_id`|string|not null, indexed, unique
`project_id`|string|not null, indexed, unique
`created_at`|datetime|not null
`updated_at`|datetime|not null