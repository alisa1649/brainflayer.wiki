# HTML
GET "/" - StaticPagesController#root

# API Endpoints 
## Users
* GET /api/users/:id/ - Display the user's show page
* POST /api/users/ - Sign up a new user

## Decks
* GET /api/:user_id/decks - Shows all decks created by a given user (nested index)
* GET /api/decks - returns decks related to search terms
* GET /api/decks/:id - returns a deck
* POST /api/decks - create a deck
* PATCH /api/decks/:id - edit a deck
* DELETE /api/decks/:id - remove a deck

## Cards

* POST /api/cards - creates a cards
* PATCH /api/cards/:id - edit a cards
* DELETE /api/cards/:id - remove a cards


## Sessions
* POST /api/session/ - Signs in user
* DELETE /api/session/ - Signs out user