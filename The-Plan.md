## Goals ##
1. Easy to use RESTful API server.
2. Unrestricted implementation, it can be used for anything(books, movies, etc).

## TODO ##
1. A RESTful api server in order to serve user recommendations and to update them.
2. Apache HBase in order to store user data and recommendations
3. Friends recommendations.
4. GUI for testing
5. Dynamically changing user recommendation based on choices.

## Database implementation ##
* Each user is going to have assigned an unique id.

* In the database I will have for each user:
 * A list of friends, each with a certain rating (I can get the best friends with the Facebook API). I assume that your best friends have the same preferences as you. I need this because I want to show you the best recommendations first.
 * A list of recommendations based on your previous history. It will be updated every time you access a new item.
 * A list of items recommended by you, directly ( a button like "Recommend", sharing is caring).
 * A score based on your preferred categories, determined by the items you selected/recommended.

* A list of items to recommend. Each item is going to have:
 * item id
 * A score based on its type (an item can be in more than one category)
 * A score based on its rating (number of accesses/ user rating)
 * Date of insertion
 * Publisher

## The GUI ##
* Every user will be able to see a list of recommended items, based on categories.
* I will display 3 preferred categories, and he will be able to go left or right through the global rating. 
 * The first one is going to be of the same category as the article currently being read.
 * The second one is going to be system made recommendations based on a neural networks algorithm.
 * The third one is going to be represented by partially random made suggestions based also on the neural networks algorithm (I am going to randomly change the weights with a +- delta).
* Under it, I will have the friends pick, where I will show the friends recommended articles, based on rating, friend score and preferred category. If the friends do not have recommended articles, then it is going to have articles recommended for his friends. If he has no friends, then it is not going to exist.
* Under it, I will have the latest added items sorted by global score and preferred categories.
![GUI IMAGE](https://docs.google.com/drawings/d/1YdS73FwkTs6QWMsbxPIhj3YGK2CLEPDsZN2SC5F-VfA/pub?w=960&h=720)

## Schedule ##
Total time: 16 weeks
* week 1 - 2 
 * Learning java Spring and basic implementation of the REST api.
 * Basic architecture design
* week 3 - 4
 * Implementation of HBase and basic database design, as presented above.
 * Implement endpoints for the REST api in order to easily work with the items in the database.
 * Create database script to easily populate it.
* week 5
 * Implement the friend recommendation.
 * Make a basic survey, in order to find user preferences with recommendations.
* week 6 - 7 
 * Implementation of the related articles algorithm 
 * Add necessary data to the database.
* week 8 - 11
 * Implement the recommended articles algorithm.
* week 11 - 16
 * Work on improving the related articles algorithm and the recommended articles algorithm.
 * Find a good way of getting the user out of his own sphere, adding new articles, on each refresh