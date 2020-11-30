## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `full_name`       | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `location`        | string    | allow null                |
| `school`          | string    | allow null                |
| `gender`          | string    | not null                  |
| `birth_date`       | string    | not null                  |
| `written_bio`     | text      | allow null                |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `full_name`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `posts`
| column name   | data type| details                          |
|---------------|----------|----------------------------------|
| `id`            | integer  | not null, primary key            |
| `body`          | text     | not null                         |
| `author_id`     | integer  | not null, indexed, foreign key   |
| `other_user_id` | integer  | allow null, indexed, foreign key |
| `created_at`    | datetime | not_null                         |
| `updated_at`    | datetime | not_null                         |
* `author_id` references `users`
* `other_user_id` references `users`
* index on `author_id`
* index on `other_user_id`

## `comments`
| column name| data type| details                        |
|------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |
| `body`       | text     | not null                       |
| `author_id`  | integer  | not null, indexed, foreign key |
| `post_id`    | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not_null                       |
| `updated_at` | datetime | not_null                       |
* `author_id` references `users`
* `post_id` references `posts`
* index on `author_id`
* index on `post_id`