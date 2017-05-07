**Algorithms.java** is the class I use to sort cards and also shuffle them.  
  
_`public static void shuffleList(ArrayList a)`_  
This method shuffles the elements of the `ArrayList` a into a random order.  
  
_`private static void swap(ArrayList a, int i, int change)`_  
This method swaps two elements in the `ArrayList` a - one from index `i` and another from index `change`.  
  
_`public static Card[] generateDeckOfCards()`_  
This method generates a standard deck of cards without jokers.  
  
_`public static ArrayList<Card>[] random4Hands()`_  
This method generates a deck of cards (via `generateDeckOfCards()`) and then splits them into 4 hands.  
  
_`public static void sortHand(Hand h)`_  
This method sorts a Hand by each of its card's values via `sortCardList(h.getCards())`.  
  
_`private static void sortCardList(ArrayList<Card> hand)`_  
This method sorts an `ArrayList` of `Card`s by its value. (The value used for sorting is retrieved by the `getSortingValue()` method in every card.)  
  
_`private static ArrayList<Card> bubbleCards(ArrayList<Card> list)`_  
This method sorts an `ArrayList` of `Card`s by its value and returns the sorted list. (The value used for sorting is retrieved by the `getSortingValue()` method in every card.)  
  
_` public static ArrayList<Card> bubbleCardsByValue(ArrayList<Card> list)`_  
This method sorts an `ArrayList` of `Card`s by its value and returns the sorted list. (The value used for sorting is retrieved by the `getValue()` method in every card.)  
  
_`public static ArrayList<Card> sortedCardsOfSuit(ArrayList<Card> cards, int suit)`_  
This method sorts all of the cards of a certain suit, given by `suit`. It then returns the sorted list.  
  
_`public static int howManyofSuit(ArrayList<Card> cards, int suit)`_  
This method finds how many cards of suit `suit` there are in the `ArrayList` `card`. It then returns that number.  
  
_`public static void checkIfBS()`_  
This method checks for duplicate Cards.  
  
_`public static ArrayList<IPlayer> bubblePlayersByScore(ArrayList<IPlayer> players)`_  
This method sorts `IPlayer`s by their score.  
  
_`public static int findKey(ArrayList<Card> cards, Card toFind)`_  
This method looks for the key of a `Card` in an `ArrayList` `cards`.  