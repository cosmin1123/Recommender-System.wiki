## GET - Read ##
* relatedArticles
 * It will return the articles related to this article. Receives: 
  * itemId

* recomendedArticles
 * It will return the articles recommended for the user. Receives:
  * userID

* friendRecomendedArticles
 * It will return the articles recommended for the user, by his friends. Receives:
  * userId

* latestArticles
 * Returns the latest articles

## POST - Create ##
* useradd
 * userId
 * values
* itemadd
 * itemId
 * values

## PUT - Update ##
* updatehistory
 * userId
 * itemid
* updateUser
 * userId
 * values
* updateItem
 * itemId
 * values
* adddirectrecommendation
 * userId
 * itemId

## DELETE - Delete ##
* userdelete
 * userId
 * values
* itemdelete
 * itemId
 * values