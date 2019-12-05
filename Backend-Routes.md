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
* `GET /API/dreams` retrieves dreams filtered by `data/params`
* `GET /API/dreams/:id` retrieves a single dream
* `POST /API/dreams` creates a dream
* `PATCH /API/dreams/:id` edits a dream
* `DELETE /API/dreams/:id` deletes a dream
### `aspirations(likes)`
* `POST /API/:dream_id/aspire` aspire a dream
* `DELETE /API/:dream_id/aspire` un-aspire a dream
### `insights(replies)`
* `GET /API/:dream_id/insights` retrieves all insights of given a dream
* `POST /API/:dream_id/insights` creates an insight
* `PATCH /API/:dream_id/insights` edits an insight
* `DELETE /API/:dream_id/insights` deletes an insight