# Routes
## HTML
`GET / StaticPagesController#root`
## API Endpoints
### `authors`
* `GET /api/authors` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/authors` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `fables`
* `GET /api/fables` - returns relevant fables (filtered by data/params)
* `GET /api/fables/:id` - returns fable
* `POST /api/fables` - creates a fable
* `PATCH /api/fables/:id` - edit a fable
* `DELETE /api/fables/:id` - remove a fable
* `UPDATE /api/fables/:id/edit` - update a fable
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
* `/authors/:userId` - user profile
* `/fables/new` - create a fable
* `/fables/:fableID` - fable show
* `/fables/:fableID/edit` - update a fable