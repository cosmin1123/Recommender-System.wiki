## Entities
* users
 * user id                                - String
 * user preferred categories              - array of strings
 * top friends                            - array of user ids
 * item history                           - array of item ids
 * items recommended directly by the user - array of item ids
 * items recommended for the user         - array of item ids (caching)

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
* Get item department
* Get item category
* Get item author
* Get item rating given by a certain user (qualifier = user id)

## Design ##
### Table Name - Users ###
<table>
<tr>
<td>Row key</td>
</tr>
<tr>
<td>User id</td>
<td>Preferred categories</td>
<td>Top friends</td>
<td>Item history</td>
<td>Items recommended directly</td>
</tr>
<tr>
<td></td>
<td>Preferred categories</td>
<td>Top friends</td>
<td>Item history</td>
<td>Items recommended directly</td>
</tr>
<tr>
<td></td>
<td> array list of categories</td>
<td> array list of user ids</td>
<td> array list of item ids</td>
<td> array list of items</td>
</tr>
</table>

### Table Name - Items ###
<table>
<tr>
 <td> Row key </td>
</tr>
<tr>
 <td> Item id</td>
 <td> Name </td>
 <td> Content url</td>
 <td> Date created </td>
 <td> Title </td>
 <td> Short title </td>
 <td> Keywords </td>
 <td> Department </td>
 <td> Category </td>
 <td> Collection references </td>
 <td> Author </td>
 <td> Ratings </td>
</tr>

</table>