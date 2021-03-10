Create User
| Field | Direction |
|-------|-----------|
| User  | In |
| Password  Hash | In |

Log in
* User
* Password Hash

Get Games List
{Game ID, Game Name, Number of Players}

Get User List
{Username}

## Create Game
| Field     | Direction |
|-----------|-----------|
| Number of Players  | In        |
| Game ID  | Out |

Join Game
*Game ID

Get Seats
{Seat, Ready Status, Username}

Take Seat
*Seat Number

Send Chat Message
*Message

Set Ready Status
*Status

Create Bid
*Tricks
*Shoot Number
*Trump

Play Card
*Rank
*Suit

Transfer Card
*Seat
*Rank
*Suit

Throw Away Card
*Rank
*Suit

Leave Game

Log Out