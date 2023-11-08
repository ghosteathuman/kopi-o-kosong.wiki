This app does not require authentication.

"User" can create boards.

Boards can contain multiple columns, title, has public/private visibility.

A card can only be in a column at a time, contains title and body.

A "user" can vote on a card only once.

Since there is no authentication, what boards a user have access to is via what boards the user have on their session. ([SecureRandom.urlsafe_base64](https://apidock.com/ruby/SecureRandom/urlsafe_base64/class))
If a user try to accesss a board that does not exist in their session, the board's visibility is checked. If the board is public, it is added to the list of boards they have access to.
