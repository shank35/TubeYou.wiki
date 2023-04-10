# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `First Name`      | string    | not null, indexed         |
| `Last Name`       | string    | not null, indexed         |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many videos`
* `has_many comments`
* `has_many likes`

## `videos`
| column name   | data type | details              |
|---------------|-----------|----------------------|
| `id`          | integer   | not null, primary key|
| `title`       | string    | not null             |
| `description` | text      |                      |
| `views`       | integer   |                      |
| `likes`       | integer   |                      |
| `user_id`     | integer   | not null, indexed    |
| `created_at`  | datetime  | not null             |
| `updated_at`  | datetime  | not null             |
* `user_id` references `users`
* index on `user_id`
* `has_many comments`
* `has_many likes`
* `belongs_to user`

## `likes`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `liker_id`         | integer   | not null, indexed, unique, foreign key |
| `video_id`         | integer   | not null, indexed, unique, foreign key |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* `liker_id` references `users`
* `video_id` references `videos`
* index on `liker_id, unique:true`
* index on `video_id, unique:true`
* `belongs_to liker`

## `comments`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `content`           | text      | not null                       |
| `video_id`          | integer   | not null, indexed, foreign key |
| `author_id`         | bigint    | not null, indexed, foreign key |
| `parent_comment_id` | bigint    | indexed, foreign key           |
| `author_id`         | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `video_id` references `videos`
* `author_id` references `users`
* index on `video_id`
* index on `author_id`
* `has_many likes`
* `has_many replies`
* `belongs_to author`
* `belongs_to video`
* `belongs_to author`
* `belongs_to parent_comment



## `views`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `video_id`          | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `video_id` references `videos`
