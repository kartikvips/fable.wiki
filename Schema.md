# Database Schema

## `users`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`firstname`|string|not null, indexed|
|`lastname`|string|not null, indexed|
|`email`|string|not null, indexed, unique|
|`img_url`|string|not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `full_name`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `fables`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`body`|string|not null|
|`user_id`|integer|not null, indexed, foreign_key|
|`category_id`|integer|not null, indexed, foreign_key|
|`published_date`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on `user_id`

## `comments`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`body`|string|not null|
|`user_id`|integer|not null, indexed, foreign_key|
|`fable_id`|integer|not null, indexed, foreign_key|
|`published_date`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `likes`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign_key|
|`fable_id`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `bookmarks`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign_key|
|`fable_id`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|