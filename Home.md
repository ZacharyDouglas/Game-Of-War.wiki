# War The Card Game

This is a basic program in C# that uses ASP.net to display the results of the game in text form.

The War game works as follows:

* A deck of 52 cards is initialized. 
* The dealer randomly deals the cards so each player has 26 cards
* Each player flips 1 card and compares the card value.  If one player's card has a higher value, that player wins both cards.
* In the event of a tie, there is a tie breaker where each player lays down an additional 4 cards.  Each card is flipped one at a time until one player's card has a higher value.  In this case, the winner takes all 10 cards played during their turn.
* Currently, the game is only programmed to go 5 rounds.
