
Cards and Integers
========================================


Any of the cards in a standard deck of 52 cards can be
represented as an integer between 0 and 51, inclusive.
On the page, this will be referred to as the **Integer Representation** of the card,
or just written as ***n***.

We will use a [Standard 52 card deck](https://en.wikipedia.org/wiki/Standard_52-card_deck), with 13 **Ranks** and 4 **Suits**.


## Suits

This number can be calculated by the div operation:
Let: *n* = the integer representation of the card:
> Suit = *n* Div 13

which will return a number between 0 and 3.


Integer (*n*) Range | *n* div 13 | Suit
--|--|--
{0, ..., 12} | 0 | ♠ Spades
{13, ..., 25} | 1 | ♦ Diamonds
{26, ..., 38} | 2 | ♥ Hearts
{39, ..., 51} | 3 | ♣ Clubs


## Rank 


The **rank** of a card is the number or face card value.  There are 13 ranks
per suit. This can be calculated from our integer representation using the modulo operation, and by
adding 1 at the end.
> Rank = (*n* Div 13) + 1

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


## Extra Examples


Here are some more examples of cards with integers > 13.

Integer | Card Number | Card Suit  
--|--|--
13 | Ace  | ♦ Diamonds
25 | King | ♦ Diamonds
26 | Ace  | ♥ Hearts
38 | king | ♥ Hearts
39 | Ace  | ♣ Clubs
51 | King | ♣ Clubs


## Unicode

The system above works nicely with these Unicode values,
which also use a similar ordering of suits and ranks.

* Replace our suit values {0-3}  with {A-D}.
* Replace rank numberings {10, 11, 12, 13} with {A, B, C, D}.
* In the example table below, *x* = rank number.

Unicode Range | Our Suit Value | Suit
--|--|--
U+1F0Ax | 0 | ♠ Spades 
U+1F0Bx | 1 | ♦ Diamonds
U+1F0Cx | 2 | ♥ Hearts
U+1F0Dx | 3 | ♣ Clubs

Some of the symbols if you want to copy-paste.

* U+1F0Ax    🂡   🂢   🂣   🂤   🂥   🂦   🂧   🂨   🂩   🂪   🂫   🂬   🂭   🂮   
* U+1F0Bx     🂱   🂲   🂳   🂴   🂵   🂶   🂷   🂸   🂹   🂺   🂻   🂼   🂽   🂾   
* U+1F0Cx     🃁   🃂   🃃   🃄   🃅   🃆   🃇   🃈   🃉   🃊   🃋   🃌   🃍   🃎   
* U+1F0Dx     🃑   🃒   🃓   🃔   🃕   🃖   🃗   🃘   🃙   🃚   🃛   🃜   🃝   🃞   

### Links

* [Wikipedia - Playing cards in Unicode](https://en.wikipedia.org/wiki/Playing_cards_in_Unicode)  has some quick and useful information.
* [Unicode Official Standard - Playing cards (PDF)](https://www.unicode.org/charts/PDF/U1F0A0.pdf)  is more detailed and official.

