**Board.java** represents the playing board. It handles inter-player interactions as well as keeping track of the cards played.  
  
_`private ArrayList<Card> played`_  
This `ArrayList` tracks all of the `Card`s played so far.  
  
_`private ArrayList<IPlayer> players`_  
This 'ArrayList` contains all of the players.  
  
_`private int round`_  
This `int` keeps track of the number of rounds played so far.  
  
_`private boolean heartsBroken`_  
This 'boolean` keeps track of whether Hearts has been broken yet.  
  
_`public Board(int players)`_  
This constructor creates a `Board` and places all of the players into the 'ArrayList` `players`.  
  
_`public boolean acceptCard(Card c)`_  
This method allows a card to be played. All legality checks are done in the `Player` or `CPU` classes.  
  
_`public void clearBoard()`_  
This method deletes all of the previously played cards from `played`.  
  
_`public int highestValueOfFirstSuit()`_  
This method returns the highest value of the card played in the hand.  
  
_`public void addPlayer(IPlayer player)`_  
This method adds an `IPlayer` to the `ArrayList` `players`.  
  
_`public void addAllPlayers(ArrayList<IPlayer> players)`_  
This method adds all of the players in the method parameter `players` to the object parameter `players`.  
  
_`public void startRound()`_  
This method starts a new round of Hearts and initializes everything.  
  
_`private void showRankings()`_  
This method shows the rankings of the players.  
  
_`private boolean anyScoresAbove100()`_  
This method checks if any of the players' scores are above 100. If so, then it returns `true`.  
  
_`private synchronized void pass()`_  
This method replicates the part of Hearts when you pass cards around.  
  
_`private boolean doContinue(Scanner s)`_  
This method returns a boolean contingent on whether the user types "yes" or "no" when prompted.  
  
_`private synchronized void startPlay()`_  
This method starts the playing portion of the round.  
  
_`private int playMiniRound(HashMap<String, Card> played, String starter)`_  
This method plays a "miniround," or a part of a round that ends when someone takes the trick of cards.  
  
_`private int whoIsStarter(String starter)`_  
This method takes a `String` as a name and returns the key in the `ArrayList` `players` it is in.