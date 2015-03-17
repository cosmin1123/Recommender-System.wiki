## Hbase format
HBase is an open source, non-relational, distributed database modeled after Google's BigTable and written in Java. It is developed as part of Apache Software Foundation's Apache Hadoop project and runs on top of HDFS (Hadoop Distributed Filesystem), providing BigTable-like capabilities for Hadoop. That is, it provides a fault-tolerant way of storing large quantities of sparse data (small amounts of information caught within a large collection of empty or unimportant data, such as finding the 50 largest items in a group of 2 billion records, or finding the non-zero items representing less than 0.1% of a huge collection).

Hbase is divided into tables. Each table has a name.
Then, each table has multiple row keys.
Each row key can have multiple families (columns).
Each family can have multiple qualifiers.
Each qualifier has a value.

<table>
Table name
<tr>
<td>Row key</td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>
</tr>

<tr>
<td></td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>
</tr>

<tr>
<td></td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>
</tr>


<tr>
<td>Row key</td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>
</tr>

<tr>
<td></td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>
</tr>

<tr>
<td></td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>
</tr>


<tr>
<td>Row key</td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>

<td>Family</td>
<td></td>
</tr>

<tr>
<td></td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>

<td>Qualifier</td>
<td>Qualifier</td>
</tr>

<tr>
<td></td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>

<td>Value</td>
<td>Value</td>
</tr>

</table>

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
 <td>  </td>
 <td>  </td>
 <td> TFIDF </td>
 <td>  </td>
 <td>  </td>
 <td> Content </td>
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
 <td>User id <td>User id</td>  <td>User id</td></td>
 <td> Word </td>
 <td> Word </td>
 <td> Word </td>
 <td> Content </td>
</tr>

<tr>
 <td> String</td>
 <td> String </td>
 <td> String </td>
 <td> Date </td>
 <td> String </td>
 <td> String </td>
 <td> Array of Strings </td>
 <td> String </td>
 <td> String </td>
 <td> Array of collection URLs </td>
 <td> String </td>
 <td>Double <td>Double</td>  <td>Double</td></td>
 <td>Double <td>Double</td>  <td>Double</td></td>
 <td> String </td>
</tr>
</table>

### Table Name - TFIDF ###
* One row will be used to hold the total article number
<table>

<tr>
<td>Row key - word</td>
</tr>

<tr>
<td>Total file appearances</td>
</tr>


<tr>
<td>Total file appearances</td>
</tr>

<tr>
<td> Integer </td>
</tr>
</table>