# HTML
`GET /` - `StaticPagesController#root`

# API Endpoints 
### `users`
* POST /api/users/ - Sign up a new user


### `session`
* POST /api/session/ - Signs in user
* DELETE /api/session/ - Signs out user

### `decks`
* GET /api/decks/:id - Returns a deck's information and all it's cards 
* GET /api/decks - Shows all decks created by the current user
* GET /api/decks/search - returns decks related to the given query string
* POST /api/decks - create a deck
* PATCH /api/decks/:id - edit a deck's name/tag/objective fields
* DELETE /api/decks/:id - delete a deck

### `cards`
* GET /api/:deck_id/cards - get list of cards for given deck 
* POST /api/deck/:deck_id/cards - creates a card
* PATCH /api/cards/:id - edit a card
* DELETE /api/cards/:id - delete a card

### `tags` **BONUS**
* POST /api/tags - Create a new tag 
* GET /api/tags - Get list of all tags (tags index)

