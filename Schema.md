## Users

| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed, unique |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null                  |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

* index on `username, unique: true`.
* index on `email, unique: true`.
* index on `session_token, unique: true`.


## Notes

| `column name` | `data type` | `details`                    |
|---------------|-------------|------------------------------|
| `id`          | integer     | not null, primary key        |
| `title`       | string      | default: "Title"             |
| `body`        | text        | default: "Empty Note"        |
| `author_id`   | integer     | not null, index, foreign key |
| `pinned`      | boolean     | not null, default: false     |
| `created_at`  | datetime    | not null                     |
| `updated_at`  | datetime    | not null                     |
| `color`       | string      | not null, default: black     |
| `img_url`     | string      |                              |
| `reminder`    | datetime    |                              |
| `archived`    | boolean     | not null, default: false     |

* `author_id` references `users`.
* index on `author_id`.


## Labels

| `column name` | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `label`       | string    | not null              |
| `user_id`     | integer   | not null, foreign key |
| `post_id`     | integer   | not null, foreign key |

* `user_id` references `users`.
* `post_id` references `posts`.
* index on `[:label, :user_id], unique: true`.  A user cannot have the same label more than once.
* index on `[:label, :post_id], unique: true`.  A post cannot have the same label more than once.


## Collaborations
| `column name`     | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `post_id`         | integer   | not null, foreign key |
| `collaborator_id` | integer   | not null, foreign key |

* `post_id` references `posts`.
* `collaborator_id` references `users`.
* index on `[:post_id, :collaborator_id], unique: true`.  A post cannot be shared with the same collaborator more than once.
