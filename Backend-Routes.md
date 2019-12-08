## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users (dreamers)`
* `GET /api/users` fetches user data 
* `GET /api/users/:user_Id` fetches a single users data 
* `POST /api/users` creation of new user
### `session`
* `POST /api/session` login
* `DELETE /api/session` logout
### `posts (dreams)`
* `GET /API/posts` retrieves posts (dreams) filtered by `data/params`
* `GET /API/posts/:post_id` retrieves a single post (dream)
* `POST /API/posts` creates a post (dream)
* `PATCH /API/posts/:post_id` edits a post (dream)
* `DELETE /API/posts/:post_id` deletes a post (dream)
### `likes (aspirations)`
* `POST /API/:post_id/likes` like a post
* `DELETE /API/:post_id/likes` un-like a post
* `GET /API/:user_id/likes` retrieves all likes (aspirations) of given a user
### `follows (daydreamers)`
* `POST /API/:user_id/follow` follow a user
* `DELETE /API/:user_id/follow` un-follow a user
* `GET /API/:user_id/follow` retrieves all follows (daydreamers) of given a user
### `replies (insights) BONUS`
* `GET /API/:post_id/reply` retrieves all replies (insights) of given a post
* `POST /API/:post_id/reply` creates a reply (insight)
* `PATCH /API/:post_id/reply` edits a reply (insight)
* `DELETE /API/:post_id/reply` deletes a reply (insight)