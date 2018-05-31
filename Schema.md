# Database Schema

## `authors`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`full_name`|string|not null, indexed|
|`email`|string|not null, indexed, unique|
|`img_url`|string|not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `full_name, unique: true`
* index on `session_token, unique: true`

## `fables`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign_key|
|`category_id`|integer|not null, indexed, foreign_key|
|`published_date`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `author_id` references `users`
* index on `author_id`

## `comments`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign_key|
|`category_id`|integer|not null, indexed, foreign_key|
|`published_date`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `likes`

|column name|data type|details| 
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null, indexed, foreign_key|
|`fable_id`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|