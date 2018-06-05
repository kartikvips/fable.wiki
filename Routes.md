# Routes
## HTML
`GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information 
* `POST /api/users` - sign up
* `PATCH /api/users` - returns the user information 
* `POST /api/users/:user_id/follow` - follow user
* `DELETE /api/users/:user_id/follow` - unfollow user
* `POST /api/users/:fable_id/bookmarks` - bookmark a fable
* `DELETE /api/users/:fable_id/bookmarks` - delete bookmark
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `fables`
* `GET /api/fables` - returns relevant fables (filtered by data/params)
* `GET /api/fables/:fable_id` - returns fable
* `POST /api/fables` - creates a fable
* `PATCH /api/fables/:fable_id` - edit a fable
* `DELETE /api/fables/:fable_id` - remove a fable
* `UPDATE /api/fables/:fable_id/edit` - update a fable
### `likes`
* `POST /api/fables/:fable_id/likes` - like a fable
* `DELETE /api/fables/:fable_id/likes` - unlike a fable
### `comment`
* `POST /api/fables/:fable_id/comment` - comment on a fable
* `DELETE /api/fables/:fable_id/comment` - delete comment on a fable


## Frontend Routes
* `/` - splash page
* `/login`
* `/signup`
* `/feed` - fable feed, homepage
* `/users/:userId` - user profile
* `/fables/new` - create a fable
* `/fables/:fableID` - fable show
* `/fables/:fableID/edit` - update a fable