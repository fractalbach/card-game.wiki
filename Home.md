
Check this Out first
-------------------------


Check out the wiki page on [[Cards and Integers]]



The Game 
------------------------------

Based on the card game: https://en.wikipedia.org/wiki/Cheat_(game)

## Current Roadmap

- [ ] Write Specs
- [ ] Set up some github projects
- [ ] Game Logic
- [ ] Server
- [ ] Web Interface


## How the Game Works

### Beginning of Game
1. Start a game with some `number_of_players`.
2. Each `Player` is assigned a `turn_number`. (Try using a `Map: [int] → [*Player]`)
3. Shuffle the cards.  (See [Fisher-Yates Shuffle Algorithm](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle))
4. Pass out the cards to each player, starting with player 1, until there are no cards left.
5. Player 1 goes first, starting with rank = 1 (Ace).

### Round 

* Let `current_player` be the player who's turn it is.
* The Round can start with any player.
* Starts with no cards in the middle pile.


### Player Turn

* If the middle pile is empty, player can choose 1-3 cards.
* the chosen cards are added to the pile
* Set `current_player` to the next player.  Next Turn.



