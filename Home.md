# Server Endpoints

## `connection`
Response:
* `player`: String `'X'`, `'O'`, or `null` (indicating observer status)

## `play`

Checks a play for legality and emits the play to the room if it is legal.

Response:
* `error`: String containing error message if play is illegal, otherwise `null`