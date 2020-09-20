# Backend Routes

## HTML
* `GET` `/` `StaticPagesController#root`

## API
### `users`
* `POST` `/api/users` 
  * create a new user
* `PATCH` `/api/users/:id` 
  * BONUS: update user profile information (firstName, lastName, icon)

### `session`
* `POST` `/api/session`
  * login
* `DELETE` `/api/session`
  * logout

### `notes`
* `GET` `/api/notes`
  * gets all notes for the user
* `GET` `/api/notes/:id`
  * gets a specific note from db
* `PATCH` `/api/notes/:id`
  * updates a note
* `DELETE` `/api/notes/:id`
  * destroys a note
* `DELETE` `/api/notes/:note_id/tags/:id`
  * removes the note/tag association from the joins table

### `notebooks`
* `GET` `/api/notebooks`
  * gets all notebooks for the user
* `GET` `/api/notebooks/:id`
  * gets a specific notebook and all notes for the given notebook using `has_many :notes` association
* `POST` `/api/notebooks`
  * creates a notebook
* `PATCH` `/api/notebooks/:id`
  * updates a notebook
* `DELETE` `/api/notebooks/:id`
  * destroys a notebook
* `POST` `/api/notebooks/:id/notes`
  * creates a new note under this notebook
  * _clicking the add a note from the all notes page will redirect to this path using the first notebook id_

### `tags`
* `GET` `/api/tags`
  * gets all tags for the user
* `GET` `/api/tags/:id`
  * gets a tag and all notes for the given tag using `has_many :notes` association
* `POST` `/api/tags`
  * creates a new tag
* `POST` `/api/notes/:id/tags`
  * creates a tag from within a note, and adds to the joins table
* `PATCH` `/api/tags/:id`
  * updates a tag
* `DELETE` `/api/tags/:id`
  * destroys a tag