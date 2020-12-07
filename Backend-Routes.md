## HTML
* `GET /` `StaticPagesController#root`


## API Endpoints
### `users`
* `GET /api/users/:id` - User page
* `POST /api/users` - Signup page

### `session`
* `POST /api/session` - Login
* `DELETE /api/session` - Logout

### `sounds`
* `GET /api/sounds/:id` - Returns page for a sound
* `GET /api/sounds/:user_id/sounds` - Returns all sounds uploaded by user
* `PATCH /api/sounds/:sound_id` = - Updates a sound
* `POST /api/sounds/` - Upload a sound
* `DELETE /api/sounds` - Delete a sound

### `comments`
* `POST /api/sounds/:sound_id/comments` - Comment create
* `DELETE /api/sounds/:sound_id/comments/:id` - Delete Comment