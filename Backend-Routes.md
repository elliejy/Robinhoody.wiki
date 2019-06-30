## HTML
* <code>GET /</code> <code>StaticPagesController#root</code>
## API Endpoints
### <code>users</code>
* <code>GET /api/users</code> - returns the user information of displayed chirps and for the User Search feature
* <code>POST /api/users</code> - sign up
### <code>session</code>
* POST /api/session - log in
* DELETE /api/session - log out
### <code>chirps</code>
* GET /api/chirps - returns relevant chirps (filtered by data/params)
* GET /api/chirps/:id - returns chirp
* POST /api/chirps - creates a chirp
* PATCH /api/chirps/:id - edit a chirp
* DELETE /api/chirps/:id - remove a chirp
### <code>likes</code>
* POST /api/chirps/:chirp_id/likes - like a chirp
* DELETE /api/chirps/:chirp_id/likes - unlike a chirp
