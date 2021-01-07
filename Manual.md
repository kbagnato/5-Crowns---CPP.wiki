The following is a copy/paste from my manual. It lacks formatting and images.

Kevin Bagnato

Five Crowns C++

OPL Fall 2019


Manual
Bug Report
-	There are no bugs to report.

Missing Features
-	Rounds do not begin with the last player out.
-	Rounds do not end when one player goes out.
-	Cards cannot be assembled into runs or books.
-	A card is not discarded at the end of a turn.
-	There is no Computer strategy for choosing which card to discard.
-	There is no Computer strategy for using jokers or wild cards.
-	There is no Computer strategy for choosing when to go out.
-	There is no Help Mode.

Feature Report
-	There are no additional features to report.

Class Descriptions

Card

This class represents a playing card by maintaining a value and a suit (both stored as characters.) The constructor will default both values to be 0 for easily determining uninitialized chards. Initialized cards are validated in the overloaded constructor. There are selectors and mutators for these variables as well a function to determine the score of the card (e.g. 3 for ‘3’, 11 for ‘Jack’, 50 for ‘Joker’, etc.).

Deck

This class holds an array of Cards. It is used to represent the Draw Pile, Discard Pile, and Player’s hands. There is functionality to add and remove the top Card or a given card (based on value & suit or index). A Deck can also be initialized to hold two complete decks. It can shuffle the order of the cards in hand.

Player

This class is the base class for the Human and Computer players. It has a Deck and functionality to move Cards between Decks (picking or dropping between itself and a given Deck). The pickCard and dropCard functions are virtual to allow dynamic binding during runtime.

Human

This class derives from the Player class and allows the user to decide which Cards and Decks to interact with. It uses the Player’s constructor and overwrites the pickCard and dropCard functions of its parent class.

Computer

This class derives from the Player class and implements a strategy for the computer player. It uses the Player’s constructor and overwrites the pickCard and dropCard functions of its parent class.

Round

This class represents a round during the game by storing information such as the round number, wildcard, Decks in use and pointers to the Players in play. The constructor will setup the Decks (initialize a double deck, shuffle it, deal a Card to each Player, and move the top Card to a new Deck). It will toss a coin and determine who goes first. It also steps the Player’s through their turns.

Game

This class orchestrates the overall logic of the game. It stores the Human and Computer Players, their respective scores, and the current Round. It will start a new Round and offer the user menu options between rounds. The user can save/load the current game state to/from a given text file. It will also determine who has the fewest points.

Log

•	September 11, 2019: Read through Five Crowns description and outline main classes with functions and members (1 hr). 
•	Sep 12, 2019 -  I create Cards and Deck classes and test by creating a run of 5 Cards then adding them to a Deck (2 hr)
•	Sep 13, 2019: I write shuffle, but it has duplicates in the result. To test this I used initDoubleDeck to initialize with 2 complete decks in order, then shuffled and printed them to the screen, and used an online list alphabetizer (https://alphabetizer.flap.tv) to check the order. There were plenty of duplicates, even though I followed Wikipedia’s pseudocode (https://en.wikipedia.org/wiki/Fisher–Yates_shuffle) to a T. (2 hours)
•	Sep 16, 2019: I finalized shuffle, there were duplicates because I had a double deck. (20 minutes). I created Player with added addCard and removeCard (1 hour), created Game with initialized rounds (2 hours).
•	Sep 17, 2019: I found the C++ Guidelines and Project Submission requirements on the course website and learned I need to complete these tasks (e.g. create manual, follow guidelines, etc). Spent 30m adding function comments and reviewing code. Spent 30m writing my next steps for the program (outlining round and turn).
round
1.	shuffle together 2 decks
2.	deal (round+2) cards to each player
3.	remaining cards become draw pile
4.	move the top card from the draw pile to discard pile
5.	if round == 1 then coin toss, if user calls correct then humanNext = true
else, humanNext = (humanOutLast)
6.	while (nobody went out) player.turn, human.turn
1.	if someone goes out, break loop (end round)

turn

•	draw one card (ask player which pile) 
•	assemble run or book 
•	move to discard pile (ask player which card) 
•	goOut - does the player have all runs/books?
o	if player goes out, score() everyone else
•  Sep 19, 2019: Refactored round() and created more specific functions (e.g. initRound to establish cards) (10m). Created getters/setters so things aren’t all public (20m). Researched polymorphism and created Player and Human with pseudocode outlines for definitions (30m).
•  Sep 20 2019: Trying to implement polymorphism but kept failing (45m). Redesigning my implementation plans. Previously I had round as a function in Game and would have to change the stats constantly (increment all member variables). Now I’m thinking of just creating a new Round for each round. Perhaps in a loop in the Game class to iterate through rounds. (30m). New outline for the Game and Round (above) 20min.

new idea: Round class
class Game {
int roundNum
Player human = new Human();
Player computer = new Computer();

Game::play() {
	for (int round = 0; round < MAX_ROUNDS; round++) {
		Round round = new Round(round, human, computer);
		
round.initCards()	// double deck, shuffle, deal this will be done on construction
		
		wildcard = round + 2; move to constructor

		// out will be true when a player goes out
		bool out = true;
		while (!out) {
			serialize() menu()
out = round.turn(nextPlayer)	
nextPlayer = !nextPlayer	
		}
		score(human)
		score(computer)
		printRound();
	}
}
class Round {
	int wildcard

Round::turn(Player player) {
	player.drawCard();	// [Player | Computer]::drawCard
	player.assemble();	// assemble books or runs?
	player.goOut();	// verify books and run
		return true if Player can go out, else false
}

•	I now need to pass the Players from Game to Round and need to do so using pointers. Currently, the Decks (discard and draw) are unchanged. Struggled with compiler error 2011 'class' type redefinition.  Resolved it after finding a typo in my header guard. (15m). Polymorphism success - I can create a Player human = Human() and call it’s derived functions. (20m). My program now deals cards (sets up a double deck, shuffles, deals, establishes draw and discard piles) and cycles through each round. Next I need to implement user input, turns (books/runs/scoring), and serialization. Added user menu (15m). Struggling with polymorphism (calling human’s and computer’s derived functions, not Player’s). 30m
•	Sep 23, 2019: Still struggling with polymorphism. I can’t seem to call derived classes. (60m). Been reading this page extensively for the last few days. New ideas: Move coinToss() to game because the round doesn’t care who goes first. New idea:
game {
	int round num
	int humanScore, computerScore
}
round {
	Player human, computer
	decks
}
•	Sep 24: Trying to revert to my last git commit (a successful build with rounds, a menu, and alternating players) but for some reason not working. Perhaps I should have backed up my sln file in addition to my cpp and h files. (25m) After struggling with polymorphism for the last week I will instead just build 2 separate classes (Human and Computer) without polymorphism. Review progress and code cleanup (30m). Spent 30m working on polymorphism (which is now mostly working) and I am stuck with read access violations The project builds and crashes when trying to move a card during the first round (initial dealing works and crashes on/after shuffle). (30m).
•	Sep 25: Human is now Human but Computer is still Player. The project compiles and begins round 1 (after menu selection) but then breaks after shuffling the cards. Could be an encapsulation issue, I’m reading up on it here. (10m) Work on class encapsulation with deep copy constructors and input validation (20m). Encapsulation is now breaking my old code (initializing double deck no longer changes the deck) Reading up on Const Correctness here (10min). Turns out I was not ‘const correct’. Fixed Card class, Deck constructor and addCard() (35min)
•	Oct 3, 2019: It’s been a full week since I’ve worked on this project. The last few times I broke the program and did not fix it before finishing for the day - I know understand why Dr. Kumar reinforces the notion of leaving the day’s work in working condition. Cleaned up code (20m). Add ‘m_’ to private class variables (5m). Create more copy constructors (15m). Add input validation to setter methods (10m).
•	Oct 4: Working on serialization. File input (15m) File parser - Reading the file in line by line, searching for keywords (e.g. “Round” or “Human”) and then saving the contents after ‘:’ (45m). Create function to parse string to Deck (45m). Begin working on new Round constructor to call from serialize() (10m)
•	Oct 7 - Prepend “m_” to more class members (5m). Parse next player in Round::load (5m).
•	Oct 8 - Moving Players to Round class, and individual scores to Game. This is because Round::load() will create and store the players. (20m). Map out (on paper, below) classes, members variables, member functions, gameplay outline (20m). Reread the C++ guidelines for the upteenth time - I’ve been confusing myself with the line “Do not break encapsulation: when arrays, structures or objects are passed as parameters, make local copies of them, don't create a local reference to the passed parameters.” under “Mutators”. I now understand mutators are only setter functions, not any function with complex data structures as parameters. (45m) Now serialize() will properly load and store a round from a given file (30m). 
•	Oct 9: Pen and paper to map out what I have programmed. (10m) Draw menu flowchart. (15m).  
•	Oct 11: extend flowchart and detail class call structure. (45m). Rebuild file structure to match new plan bottom right corner of the above image). Program builds. (30m). Realized that structure is only good for one round, need to implement outer loop and determine which parts will lay in Round, others in Game. (3m).
•	Oct 14: Realize the game outline outline only plays 1 round, so change that (10m). Add this outline to code (45m). Now I need to work more on polymorphism, that shit never worked for me
•	Oct 15: Go over rubric and complete the ‘low hanging fruit’ like printing the scores earned from each round etc. (20m). Create saveFile (15m). meeting with kumar (20m). 
notes from meeting with for kumar
I should have an array of Player points - agnostic to if human or computer
put players back into game, not round. pass by reference
type heads/tails, not just click
get rid of all instance “Class = Class()” - this is for pointers, and likely why my shit fucks up
need copy constructors for objects with pointers (or arrays). so not card, but deck and so on


•	oct 15 post meeting: try to implement new ideas. (25m). moving players and decks to game. this was my first idea - one game with the players and cards. my problems became too big when I started moving them back and forth without a strong idea. from here I will pass variables by reference (players, decks, etc) and use Round to do things like moving cards and calculating runs/books and score. Round::turn will now take a 3 pointers (1 Player and 2 Decks) to be agnostic.
•	Oct 16 struggle with trying to pass my players by reference to the round object. still no good. running in circles. (2.5 hrs)
•	Oct 17: Rebuilding game::play from scratch. Game no longer has one round object to modify between rounds- now a new Round object is created for each round. Round also has pointers to Human and Computer objects, which allow the program to modify them by reference and therefore not lose data. With this same idea removeCard now accepts a Deck by reference, so a shallow copy is not created. Now the game can iterate through all Rounds, and properly deal cards from the draw pile. (1 hr). Cleaned up some code (commented out Player[] references, now just using Human and Computer which are still derived from Player). (15m). Changed the end of Game::load() to now return a Round object rather than setting the now non-existent Round member of the Game class (10m). I also need a way to reference the round object which is now no longer stored as a member of Game but rather created in local scope. Hmmmm, this poor planning is why I keep flip flopping member variable locations (25m).
•	Oct 18: redid the end of load() to not create local variables but instead dynamically allocate new space with ‘new’ and set pointers to these values. The game can now successfully save and load states. (30m). Test load, realize draw cards are never set, debug to find a typo (15m). Reorganize game::play logic to create the round first, then ask the user to load a game (to avoid losing the loaded data) (15m).
•	Oct 20: delete the previous round before creating a new one (5m). make the computer pick a card from the draw pile if discard is empty, else pick randomly.issues with polymorphism - why doesn’t the computer class recognize the player’s pickCard function? I remember planning on having a ‘virtual pickCard(deck, deck)’ in the Player class but there is no shared. Lots of trial and error and now it builds (45m). Working on dropCard when I realized the pickCard does not actually remove a card from the deck it takes from (because I’m passing my value and not reference)
•	Oct 21: Code cleanup (45m). Write this manual (45m)..
•	Oct 22: Code cleanup (45m). Write this manual (45m).
 
Screenshots
 
Start of the Game

 
Beginning of the Round after the user calls the coin toss

 
User selecting a Card from the Discard Pile, followed by the user dropping the second card in their hand. The user is now prompted to end the Round.

 
The computer picking a Card from the Draw Pile, followed by computer dropping a card. The user is again prompted to end the Round.

 
Transitioning between Rounds. The Player to end the round (mock going out) will be the first to play in the next Round.
