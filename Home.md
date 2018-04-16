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






Cards and Integers
----------------------------------


Any of the cards in a standard deck of 52 cards can be
represented as an integer between 0 and 51, inclusive.


### Suits

Although suits in this game do not rank higher than each other,
a similar concept can be used to match a range of integers to a suit.
We will use the suit ranking system from Bridge, which is 
**Ascending alphabetical order**.

See https://en.wikipedia.org/wiki/High_card_by_suit


This number can be calculated by the div operation:
Let: *n* = the integer representation of the card:
> `n` Div `13`
which will return a number between 0 and 3.



Integer (*n*) Range | *n* div 13 | Suit
--|--|--
{0, ..., 12} | 0 | ♣ Clubs
{13, ..., 25} | 1 | ♦ Diamonds
{26, ..., 38} | 2 | ♥ Hearts
{39, ..., 51} | 3 | ♠ Spades 


### Rank 


The **rank** of a card is the number or face card value.  There are 13 ranks
per suit. 


The rank can be found using the modulo operation, and by
adding 1 at the end.
> (`n` Div `13`) + 1

The face cards can be changed later if needed, and the numbered values 
2 through 10 can be left as is.
Here are some example:

(*n* mod 13) + 1 | Card Rank
--|--
1 | Ace
{2, ... , 10} | Numbered Rank
11 | Jack
12 | Queen
13 | King

### Extra Examples

Here are some more examples of cards with integers > 13.

Integer | Card Number | Card Suit  
--|--|--
13 | Ace  | ♦ Diamonds
25 | King | ♦ Diamonds
26 | Ace  | ♥ Hearts
38 | king | ♥ Hearts
39 | Ace  | ♠ Spades 
51 | King | ♠ Spades 


### Unicode



If you want to print the playing cards, there's always Unicode:
https://en.wikipedia.org/wiki/Playing_cards_in_Unicode


Also, look at the official Unicode pdf chart: 
https://www.unicode.org/charts/PDF/U1F0A0.pdf


The system above works nicely with these Unicode values,
which also use a similar ordering of suits and ranks.

* Replace our suit values {0-3}  with {A-D}.
* Replace rank numberings {10, 11, 12, 13} with {A, B, C, D}.
* In the example table below, *x* = rank number.

Unicode Range | Our Suit Value | Suit
--|--|--
U+1F0Ax | 0 | ♣ Clubs
U+1F0Bx | 1 | ♦ Diamonds
U+1F0Cx | 2 | ♥ Hearts
U+1F0Dx | 3 | ♠ Spades 

Some of the symbols if you want to copy-paste.

* U+1F0Ax    🂡   🂢   🂣   🂤   🂥   🂦   🂧   🂨   🂩   🂪   🂫   🂬   🂭   🂮   
* U+1F0Bx     🂱   🂲   🂳   🂴   🂵   🂶   🂷   🂸   🂹   🂺   🂻   🂼   🂽   🂾   
* U+1F0Cx     🃁   🃂   🃃   🃄   🃅   🃆   🃇   🃈   🃉   🃊   🃋   🃌   🃍   🃎   
* U+1F0Dx     🃑   🃒   🃓   🃔   🃕   🃖   🃗   🃘   🃙   🃚   🃛   🃜   🃝   🃞   