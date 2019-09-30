# HTML
* GET / StaticPagesController#root

# API Endpoints
### users
* GET /api/users - returns users information including reservations and reviews
* POST /api/users - new user
### session
* POST /api/session - log in
* DELETE /api/session - log out
### locations
* GET /api/locations/:id - returns location information
* POST /api/locations - creates new location
* DELETE /api/locations/:id - removes location
### bnbs
* GET /api/bnbs/:id - returns bnb information including reservations and reviews
* GET /api/bnbs - returns all bnbs
* POST /api/bnbs - creates a new bnb listing
* DELETE /api/bnbs/:id - removes a bnb listing
* PATCH /api/bnbs/:id - edits a bnb listing
