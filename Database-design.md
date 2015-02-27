## Entities
* users
 * user id                                - String
 * user preferred categories              - array of strings
 * top friends                            - array of user ids
 * item history                           - array of item ids
 * items recommended directly by the user - array of item ids
 * items recommended for the user         - array of item ids 

* items
 * item id               - String
 * name                  - String 
 * content url           - String
 * date created          - date
 * title                 - String
 * short title           - String
 * keywords              - array of strings
 * department            - String
 * category              - String
 * collection references - array of collection URLs
 * author                - String
 * rating                - double
 * related articles      - array of item ids

## Actions
* Find items with similar keywords
* Get newest items
* Get users rated item and item rating
* Get what users saw a certain item
* Get items seen by an user
