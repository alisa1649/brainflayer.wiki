## `/`
>   * SplashPage
>   * Login (Modal)
>   * SignUp (Modal)

## `/dashboard/`
>   * RedirectToFirstDeck

## `/dashboard/deck/:deckId`
>   * DeckNav
>     * DeckNavItem (list of all the user's decks)
>   * DeckShow (see deck info and list of cards)
>     * CardItem 
>   * DeckNew (Modal)
>     * DeckForm

## `/decks/:deckId/cards/edit`
>   * MultiCardForm

## `/decks/:deckId/cards/show`
>   * CardShow (show single card at a time for study functionality)
>     * CardFrontShow
>     * CardBackShow

## `/tags`
>   * TagIndex
>     * TagIndexItem

## `/tags/:tagId`
>   * DeckList
>     * DeckListItem

## `/search`
>   * SearchForm

## `/search/:queryString`
>   * DeckList
>     * DeckListItem
