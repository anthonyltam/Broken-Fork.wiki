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

## `couch`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`description`|string|not null
`location`|string|not null
`host` |string| not null
`host_id` |integer| not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `event`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`title` |string| not null
`location`|string|not null
`host` |string| not null
`host_id` |integer| not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `images`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`image`|blob|not null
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
`created_at`|datetime|not null
`updated_at`|datetime|not null