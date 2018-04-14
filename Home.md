## The Game 

Based on the card game: https://en.wikipedia.org/wiki/Cheat_(game)

## Current Roadmap

- [ ] Write Specs
- [ ] Set up a better roadmap in github projects
- [ ] Game Logic
- [ ] Server
- [ ] Web Interface


## How the Game Works

### Beginning of Game
1. Start a game with some `number_of_players`.
2. Each `Player` is assigned a `turn_number`. (Try using a `Map: [int] → [*Player]`)
3. Shuffle the cards.  (See [Fisher-Yates Shuffle Algorithm](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle))
4. Pass out the cards to each player, starting with player 1, until there are no cards left.


### First Player's Turn
This happens at the beginning of the game, or if there are no cards in the middle pile.
1. Set `current_rank` = 0.
2. 