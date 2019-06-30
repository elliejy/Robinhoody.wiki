## HTML
* <code>GET /</code> <code>StaticPagesController#root</code>
## API Endpoints
### <code>users</code>
* <code>GET /api/users/:id</code> - returns the user information 
* <code>POST /api/users</code> - sign up
### <code>session</code>
* <code>POST /api/session</code> - log in
* <code>DELETE /api/session</code> - log out
### <code>watchlist</code>
* <code>GET /api/watchlist</code> - returns a default watchlist for a loggedout user
* <code>GET /api/watchlist/:id</code> - returns a watchlist of a specific user
* <code>POST /api/watchlist</code> - creates a new watchlist
* <code>PATCH /api/watchlist/:id</code> - edit a watchlist
* <code>DELETE /api/watchlist/:id</code> - remove a watchlist
### <code>companies</code>
* <code>GET /api/companies/:company_i/</code> - return a company page
* <code>GET /api/companies</code> - returns an index page of all companies
