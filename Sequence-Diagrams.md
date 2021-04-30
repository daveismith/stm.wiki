To View, copy code to https://www.websequencediagrams.com/

Game Setup
```
title Game Setup

Player 1 -> Server: Create Game (Game Name, Game Settings)
Server -> Player 1: Game Created { Game Id }

loop N = 1, all additional players
    Player N->Server: Join Game (Game Id, Username)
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

Bidding
```
title Bidding

note over Server, Player 1, Player N: Deal Hand and Select First Bidder
    Server -> Server: Deal Cards
    Server -> Player 1: Update Hand [(Rank, Suit)]
    Server -> Player N: Update Hand [(Rank, Suit)]

Server -> Player 1: Update Bids (Current Bidder)
    Server -> Player N: Update Bids (Current Bidder)

note over Server, Player 1, Player N: Bidding
loop for all players
    Player N -> Server: Create Bid (Tricks, Shoot #, Trump Suit)
    Server -> Player 1: Update Bids (Seat, Tricks, Shoot #, Trump Suit, Current Bidder)
    Server -> Player N: Update Bids (Seat, Tricks, Shoot #, Trump Suit, Current Bidder)
end

Server -> Player 1: Update Trump (Seat, Tricks, Shoot #, Trump Suit)
Server -> Player N: Update Trump (Seat, Tricks, Shoot #, Trump Suit)

opt If someone shoots (diagram shows player 1 as shooting player)
loop teammates of shooting player
    Server -> Player N: Update Transfer Requests (From Seat, To Seat)
    Player N -> Player N: Selects Card
    Player N -> Server: Transfer Card (Seat, Rank, Suit)
    Server -> Player 1: Update Transfers (From Seat, To Seat, Rank, Suit)
end

Server -> Player 1: Update Throwaway Requests (Seat)
Player 1 -> Player 1: Select 2 cards to discard
Player 1 -> Server: Throw Away Card (Rank, Suit)
Server -> Player 1: Update Throwaways (Seat, Finished, Rank, Suit)
Player 1 -> Server: Throw Away Card (Rank, Suit)
Server -> Player 1: Update Throwaways (Seat, Finished, Rank, Suit)
end
end
```

Game Play
```
title Game Play


note over Server, Player N: Do Game Setup Procedure
loop while score < threshold
  note over Server, Player N: Do Bidding Procedure
  loop for number of cards in hand
    loop for number of players
      Server->Player N: Update Card Request (Seat)
      opt no activity
        Server -> Player N: Update Timeout (Seconds Remaining)
      end
      Player N->Server: Update Played Cards (Seat, Rank, Suit, Winning)
    end
    Server -> Player N: Update Tricks (Team 1, Team 2)
  end
  
  Server -> Player N: Update Scores (Team 1, Team 2)
end

Server -> Player N: End Game (Winning Team)
Player N -> Server: Leave Game
```