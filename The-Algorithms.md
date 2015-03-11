## Required data ##
* A sparse matrix for user ratings and users
<table style="width:100%">
  <tr>
    <td>User</td>
    <td>Item1</td> 
    <td>Item2</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>3</td> 
    <td>7</td>
  </tr>
  <tr>
    <td>John</td>
    <td>7</td> 
    <td>2</td>
  </tr>
</table>

## User-to-user Collaborative Filtering ##
* An algorithm used to find users with similar interests and recommend items.
* In order to find users with similar interests, we can use the Pearson correlation
  ![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-02-27%20at%2011.38.24%20AM.png)
 * where rai is the rating given by user a to item i and ra is the mean rating given by user a to the corated items.
* In order to find items that may interest the user, we can use the following formula
![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-02-27%20at%2011.40.04%20AM.png)

## Item-to-Item Collaborative Filtering ##
* An algorithm used to find items similar to the current item
![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-02-27%20at%2012.13.38%20PM.png)

## Neural network algorithm ##
* It can be used to fill the sparse rating matrix and give accurate recommendations.
* You gotta understand this my friend!!!!! see [0] -> Neural networks

Bibliography:

[0] http://www.wseas.us/e-library/conferences/2006hangzhou/papers/531-656.pdf

[1] http://www2.research.att.com/~volinsky/netflix/Bellkor2008.pdf

[2] http://arxiv.org/pdf/1406.2235.pdf

[3] http://www.cs.umd.edu/~samir/498/Amazon-Recommendations.pdf

[4] http://ieeexplore.ieee.org/xpls/icp.jsp?arnumber=6122101