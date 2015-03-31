Table on Contents:

1. [Required Data](#required-data)
2. [Related Articles](#related-articles)
 * [Item to item collaborative filtering] (#item-to-item-collaborative-filtering)
 * [Computing the similarity between two articles] (#computing-the-similarity-between-two-articles)
 * [TFIDF] (#tfidf)
3. [Recommended Articles](#recommended-articles)
 * [User to user collaborative filtering] (#user-to-user-collaborative-filtering)
4. [Machine learning recommendations](#machine-learning-recommended)
 * [Neural network algorithm] (#neural-network-algorithm)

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


# Related Articles #
## Item-to-Item Collaborative Filtering ##
* An algorithm used to find items similar to the current item
![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-02-27%20at%2012.13.38%20PM.png)

## Computing the similarity between two articles ##
* We compute the similarity using:
 * date created: used to chose between two articles that have the same related score with the current article
 * title: find the similarities in the title
 * short title: find the similarities in the short title
 * department: check if they belong to the same department
 * category: check if they belong to the same category
 * importance: articles with the same importance are shown upper in the related articles
 * publication: if they belong to the same publication they are more related
 * language: they should be in the same language in order to be related
 * author: if they have the same author they are more related
 * keywords: if they have more common keywords they are more related
 * ratings: if they have more readers and a higher mean rating, they are more related
 * collection Reference: if they belong to the same collections they are more related
 * TFIDF similarity

### TFIDF ###

* Computing the term frequency [6]

 * ![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-03-13%20at%202.21.45%20PM.png)

 * Where t f req(T,D) is the number of occurrences of a term T in the document D and tnum(D) is the total number of terms in D. A TF value depends on the number of term occurrences. This method cannot characterize documents accurately because it is not able to distinguish important words from trivial words sufficiently. Although TF values were used in a simple weight representation for terms in the fundamental prototype system, they seem to cause poor precision in the recommendations.

* Computing the Inverse document frequency [6]

 * ![](http://upload.wikimedia.org/math/b/a/e/bae842b33a4cafc0f22519cf960b052a.png)

 * N - total number of documents in the corpus
 * |{d in D : t in d}| - number of documents where the term  t  appears. If the term is not in the corpus, this will lead to a division-by-zero. It is therefore common to adjust the denominator to 1 + |{d in D: t in d}|.

* Compute the Term frequency–Inverse document frequency

 * ![](http://upload.wikimedia.org/math/e/8/1/e81492e44713270fd230d821ccebd100.png)

* Compute the similarity between two items using the Cosine similarity [5]

 * ![](http://upload.wikimedia.org/math/f/3/6/f369863aa2814d6e283f859986a1574d.png)
 

# Recommended articles #

## User-to-user Collaborative Filtering ##
* An algorithm used to find users with similar interests and recommend items.
* In order to find users with similar interests, we can use the Pearson correlation
  ![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-02-27%20at%2011.38.24%20AM.png)
 * where rai is the rating given by user a to item i and ra is the mean rating given by user a to the corated items.
* In order to find items that may interest the user, we can use the following formula
![](http://swarm.cs.pub.ro/~cdidii/upload/Screen%20Shot%202015-02-27%20at%2011.40.04%20AM.png)

# Machine learning recommended

## Neural network algorithm ##
* It can be used to fill the sparse rating matrix and give accurate recommendations.
* You gotta understand this my friend!!!!! see [0] -> Neural networks
* Inputs: article similarity, article ratings, user similarity.
* Output: article rating

Bibliography:

[0] http://www.wseas.us/e-library/conferences/2006hangzhou/papers/531-656.pdf

[1] http://www2.research.att.com/~volinsky/netflix/Bellkor2008.pdf

[2] http://arxiv.org/pdf/1406.2235.pdf

[3] http://www.cs.umd.edu/~samir/498/Amazon-Recommendations.pdf

[4] http://ieeexplore.ieee.org/xpls/icp.jsp?arnumber=6122101

[5] http://en.wikipedia.org/wiki/Cosine_similarity

[6] http://en.wikipedia.org/wiki/Tf%E2%80%93idf

[7] http://www.catalysoft.com/articles/StrikeAMatch.html