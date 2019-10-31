## HTML
  * `GET / StaticPagesController#root`

## API Endpoints
### `users`
  * `POST /api/users` new user sign up
  * `GET /api/users` 

### `session`
  * `POST /api/session` user log in / new session
  * `DELETE /api/session` user log out / destroy session

### `notes`
  * `GET /api/notes` returns relevant notes, authored and collaborations, filtered by current_user
  * `GET /api/notes/:id` return a single note
  * `POST /api/notes` creates a note
  * `PATCH /api/notes/:id` edits a note
  * `DELETE /api/notes/:id` destroys a note

### `labels`
  * `POST /api/labels/:chirp_id` - like a chirp
  * `DELETE /api/labels/:chirp_id` - unlike a chirp

### `collaborations`
  * `POST /api/collaborations/:note_id`  creates a collaboration on a single note
  * `DELETE /api/collaborations/:note_id`  deletes an existing collaboration on a single note
