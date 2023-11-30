This app does not require authentication.

"User" can create boards.

Boards can contain multiple columns, title, has public/private visibility.

A board can have potentially a large amount of columns and cards.
A board has_many columns.
A board has_many cards, through columns.

A column would need a position value, to determine how to order the columns accordingly.

A card can only be in a column at a time, contains title and body.

A card would also need a position value, to determine the order of the card.
A card would also need author information.

A "user" can vote on a card only once.

Since there is no authentication, what boards a user have access to is via what boards the user have on their session. ([SecureRandom.urlsafe_base64](https://apidock.com/ruby/SecureRandom/urlsafe_base64/class))
If a user try to accesss a board that does not exist in their session, the board's visibility is checked. If the board is public, it is added to the list of boards they have access to.
