## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information 
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `watchlist`
* `GET /api/watchlist` - returns a default watchlist for a logged-out user
* `GET /api/watchlist/:id` - returns a watchlist of a specific user
* `POST /api/watchlist` - creates a new watchlist
* `PATCH /api/watchlist/:id` - edit a watchlist
* `DELETE /api/watchlist/:id` - remove a watchlist
### `companies`
* `GET /api/companies/:company_id/` - return a company page
* `GET /api/companies` - returns an index page of all companies
