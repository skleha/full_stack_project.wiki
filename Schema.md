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
* a `user` has many `notes`.
* a `user` has many `labels`.
* a `user` has many `collaborations`.
* a `user` has many `collaboration_notes` through `collaborations`.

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
* a `note` belongs to a `user`.
* a `note` has many `labels`.
* a `note` has many `collaborations`.
* a `note` has many `collaborators` through `collaborations`.

## Labels

| `column name` | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `label`       | string    | not null              |
| `user_id`     | integer   | not null, foreign key |
| `note_id`     | integer   | not null, foreign key |

* `user_id` references `users`.
* `note_id` references `notes`.
* index on `[:label, :user_id], unique: true`.  A user cannot have the same label more than once.
* index on `[:label, :note_id], unique: true`.  A note cannot have the same label more than once.
* a `label` belongs to a `user`.
* a `label` belongs to a `note`.


## Collaborations
| `column name`     | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `note_id`         | integer   | not null, foreign key |
| `collaborator_id` | integer   | not null, foreign key |

* `note_id` references `posts`.
* `collaborator_id` references `users`.
* index on `[:note_id, :collaborator_id], unique: true`.  A note cannot be shared with the same collaborator more than once.
* a `collaboration` belongs to a `note`.
* a `collaboration` belongs to a `user`.
