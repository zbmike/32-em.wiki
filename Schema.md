# Database Schema
## `users`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|username| string |not null, indexed, unique|
|email| string |not null, indexed, unique|
|password_digest| string |not null|
|session_token| string |not null, indexed, unique|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `photos`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|photo_url|string|not null|
|title| string |not null, indexed|
|description| string | |
|privacy| integer |not null|
|location|string|not null, indexed|
|category|integer|not null, indexed|
|author_id| integer |not null, indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `author_id` references `users`
* index on `title`
* index on `location`
* index on `author_id`

## `likes`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|liker_id| integer |not null, indexed, foreign key|
|photo_id| integer |not null, indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `liker_id` references `users`
* `photo_id` references `photos`
* index on `[:photo_id, :user_id], unique:true` unique pairs

## `follows`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|user_id| integer |not null, indexed, foreign key|
|follower_id| integer |not null, indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `user_id` references `users`
* `follower_id` also references `users`
* index on `[:follower_id, :user_id], unique:true` unique pairs

## `tags`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|tag| string |not null, indexed|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* index on `tag, unique: true`

## `tagging`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|photo_id| integer |not null, indexed, foreign key|
|tag_id| integer |not null, indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `photo_id` references `photos`
* `tag_id` also references `tags`
* index on `[:tag_id, :photo_id], unique:true` unique pairs

## `galleries`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|title|string|not null|
|curator_id| integer |not null, indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `curator_id` references `users`
* index on `curator_id`

## `gallery_collections`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|photo_id| integer |not null, indexed, foreign key|
|gallery_id| integer |not null, indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `photo_id` references `photos`
* `gallery_id` references `galleries`
* index on `[:gallery_id, :photo_id], unique:true` unique pairs

## `comments`
|column name|data type|details|
|---|:---:|---|
|id| integer |not null, primary key|
|body| string |not null|
|photo_id| integer |not null, indexed, foreign key|
|commenter_id| integer |not null, indexed, foreign key|
|parent_comment_id|integer|indexed, foreign key|
|created_at| datetime |not null|
|updated_at| datetime |not null|
* `photo_id` references `photos`
* `commenter_id` references `users`
* `parent_comment_id` self references `comments`
* index on `photo_id`
* index on `commenter_id`
* index on `parent_comment_id`