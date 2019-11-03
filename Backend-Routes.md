## HTML
  * `GET / StaticPagesController#root`

## API Endpoints
### `users`
  * `POST /api/users` new user sign up

### `session`
  * `POST /api/session` user log in / new session
  * `DELETE /api/session` user log out / destroy session

### `notes`
  * `GET /api/notes` returns all notes, authored and collaborated notes, filtered by `current_user`
  * `GET /api/notes/:note_id` return a single note
  * `POST /api/notes` creates a note
  * `PATCH /api/notes/:note_id` update a note
  * `DELETE /api/notes/:note_id` destroy a note

### `labels`
  * `GET /api/labels` returns all labels filtered by `current_user`
  * `POST /api/labels` create a label
  * `PATCH /api/labels/:label_id` update a label
  * `DELETE /api/labels/:label_id` - destroy a label

### `collaborations`
  * `POST /api/collaborations/:note_id`  create a collaboration on a given note with a given user_id
  * `DELETE /api/collaborations/:note_id`  delete an existing collaboration on a note
