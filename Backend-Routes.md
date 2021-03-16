# # # HTML
GET "/" - StaticPagesController#root

# API Endpoints 
## # Users
* GET /api/users/:id/ - Display the user's show page
* POST /api/users/ - Sign up a new user
* PATCH /api/users/:id/

## # Decks
* GET /api/decks - returns relevant decks (filtered by data/params)
* GET /api/decks/:id - returns deck
* POST /api/decks - creates a deck
* PATCH /api/decks/:id - edit a deck
* DELETE /api/decks/:id - remove a deck

## # Cards
* // GET /api/cards - returns relevant cards (filtered by data/params)
* GET /api/cards/:id - returns card
* POST /api/cards - creates a cards
* PATCH /api/cards/:id - edit a cards
* DELETE /api/cards/:id - remove a cards



## # Sessions
* POST /api/session/ - Signs in user
* DELETE /api/session/ - Signs out user