To View, copy code to https://www.websequencediagrams.com/

Game Setup
```
title Game Setup

Player 1 -> Server: Create Game (Game Name, Game Settings)
Server -> Player 1: Game Created { Game Id }

loop N = 1, all additional players
    Player N->Server: Join Game (Game Id)
    Server -> Player N: OK
    Player N -> Server: Get Seats
    Server -> Player N: {Seat #, Status, Username}
    

note over Server, Player 1, Player N: Become Player
    Player N-> Server: Take Seat (Seat #)
    Server -> Player 1: Update Seats {Seat #, Status, Username}
    Server -> Player N: Update Seats {Seat #, Status, Username}
    Player N -> Server: Set Ready Status (Status)
    Server -> Player 1: Update Seats {Seat #, Status, Username}
    Server -> Player N: Update Seats {Seat #, Status, Username}

    Server -> Server: All Players Ready?

note over Server, Player 1, Player N: All Players Ready
    Server -> Player 1: Start Game
    Server -> Player N: Start Game

    Server -> Player 1: Update Hand [(Rank, Suit)]
    Server -> Player N: Update Hand [(Rank, Suit)]

    Server -> Player 1: Update Bid Request (Seat #)
    Server -> Player N: Update Bid Request (Seat #)

end
```
