## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users(dreamers)`
* `GET /api/dreamers` fetches user data 
* `POST /api/dreamers` creation of new user
### `session`
* `POST /api/session` login
* `DELETE /api/session` logout
### `dreams(posts)`
* `GET` retrieves dreams filtered by `data/params`
* `POST` creates a dream
* `PATCH` edits a dream
* `DELETE` deletes a dream
### `aspirations(likes)`
* `POST` aspire a dream
* `DELETE` un-aspire a dream
### `insights(replies)`
* `GET` retrieves all insights of given a dream
* `POST` creates an insight
* `PATCH` edits an insight
* `DELETE` deletes an insight