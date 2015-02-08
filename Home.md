# Server Endpoints

## `join`
Response:
* `player`: String `'X'`, `'O'`, or `null` (indicating observer status)
* `size`: Integer indicating board size
* `positions`: Array of arrays, current state of the board

## `play`

Checks a play for legality and emits the play to the room if it is legal.

Request:
* `row`: Integer index of the row for the play
* `col`: Integer index of the column for the play
* `player`: String `'X'` or `'O'`

Response:
* `error`: String containing error message if play is illegal, otherwise `null`

# Client Endpoints

## `play`

Request:
* `row`: Integer index of the row for the play
* `col`: Integer index of the column for the play
* `player`: String `'X'` or `'O'`
* `win`: Boolean, true if the play was a winning play

## `catsGame`

Signals the client that the game has ended with no winner.

Request: `null`