# Postgres Database Schema

## `users`
| column name     | data type | details                     |
|-----------------|-----------|-----------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many uploaded_videos`
* `has_many comments`
* `has_many likes`

## `videos`
| column name | data type | details                     |
|-------------|-----------|-----------------------------|
| `id`          | integer   | not null, primary key     |
| `title`       | string    | not null                  |
| `body`        | string    |                           |
| `uploader_id` | integer   | not null, indexed         |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
* `uploader_id` references `users`
* index on `uploader_id`
* `has_many comments`
* `has_many likes`
* `belongs_to uploader`

## `likes`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `liker_id`         | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* `liker_id` references `users`
* index on `liker_id, unique: true`
* `belongs_to liker`

## `comments`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `content`           | string    | not null                       |
| `video_id`          | integer   | not null, indexed, foreign key |
| `author_id`         | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `video_id` references `videos`
* `author_id` references `users`
* index on `video_id`
* index on `author_id`
* `has_many likes`
* `has_many replied_comments`
* `belongs_to author`