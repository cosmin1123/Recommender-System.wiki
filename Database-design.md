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

## Actions
* Get item keywords
* Get newest items
* Get user read history
* Get items seen by an user
* Get item department
* Get item category
* Get item author
* Get item rating given by a certain user (qualifier = id)