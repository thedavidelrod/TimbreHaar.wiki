##  `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | primary key, not null     |
| `username`        | string    | not null, indexed, unique |
| `bio`             |  text     |   optional
| `email`           | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | timestamp | not null                  |
| `updated_at`      | timestamp | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Sounds`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | primary key, not null          |
| `uploader_id` | integer   | not null, indexed, foreign_key |
| `title`       | string    | not null, indexed              |
| `tag`         | string    | not null, indexed              |
| `description` | string    |                                |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |

* index on `uploader_id` references `Users`
* index on `title`
* index on `tag`


## `Comments`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `author_id`  | integer   | not null, indexed, foreign_key |
| `sound_id`   | integer   | not null, indexed, foreign_key |
| `body`       | string    | not null, indexed              |
| `created_at` | timestamp | not null                       |
| `updated_at` | timestamp | not null                       |

* index on `author_id` references `Users`
* index on `sound_id` references `Sounds`
* index on `body`


