Say we have magic function that takes in a pair of records and always returns a `False` if a pair of records are distinct and `True' if a pair of records refer the the same person or organization.

Let's say that this function was pretty slow. It always took one second to return.

How long would it take to duplicate a thousand records?

Within a data set of thousand records, there are <sup>1,000&times;999</sup>&frasl;<sub>10</sub> = 499,500 unique possible pair of records. If we compared all of them using our magic function it would take six days.

But, one second is a **long** time, let's say we sped it up so that we can make 10,000 comparisons per second. Now we can get through our thousand record long dataset in less than a minute

Feeling good about our super fast comparison function, let's take on a data set of 100,000 records. Now there are <sup>100,000&times;99,999</sup>&frasl;<sub>10</sub> = 4,999,950,000 unique possible pairs. If compare all of them with our super fast comparison function, it will take six days again.

If we want to work with moderately sized data, we have to find a of making fewer comparisons.
		
## Duplicates are rare
In real world data, nearly all possible pairs of records are not duplicates. 

In this four record example below, only two pairs of records are duplicates (the first two and the last two), while there are four unique pairs of records that are not duplicates. This typical fraction of true duplicate pairs gets very small, very quickly as the length of a dataset grows.


    first name | last name | address                  | phone        |
    ------------------------------------------------------------------
    bob        | roberts   | 1600 pennsylvania ave.   | 555-0123     |
    Robert     | Roberts   | 1600 Pensylvannia Avenue |              |
    steve      | Jones     | 123 Cowabunga Lane       | 555-0000     |
    Stephen    | Janes     | 123 Cawabunga Ln         | 444-555-0000 |

If we could only compare records that were true duplicates we would not run into the explosion of comparisons. Of course if already knew where the true duplicates were, we wouldn't need to compare any individual records. Unfortunately we don't but we do quite well if just compare records that were somewhat similar.

## Blocking
Duplicate records almost always share some *thing* in common. If we define groups of data that share some thing and only compare the records in that group, or *block*, then we can dramatically reduce the number of comparisons we will make. If define these blocks well, then we will make very few comparisons and still have confidence that will compare records that truly are duplicates.

This task is called blocking, and we approach it in tow ways: predicate blocks and canopies.

### Predicate blocks
We do this approximate matching by creating a set of rules that are easy to calculate than a full comparison. This could be something like "the first 3 characters are 'abc'" or "the word 'chicago' is present in the address field".

Dedupe tries a bunch of these rules out on your training data and figures out which ones fit the best. It then splits your data up in to a bunch of buckets (usually no bigger than a few hundred records) based on them. Once we've broken the problem down in to these smaller problems, n^2 is no longer a problem.

### Predicate type blocks
The simple examples given above are called predicate blocks. 

* __the first 3 characters are 'abc'__ is an example of a 'same three char start' predicate
* __the word 'chicago' is present in the address field__ is an example of a 'token field' predicate.

Others include:
* whole field
* token field
* common integer
* same three char start
* same five char start
* same seven char start
* near integers
* common four gram
* common six gram

#### TF/IDF
Dedupe also supports [TF/IDF](http://en.wikipedia.org/wiki/Tf%E2%80%93idf) predicates. It is similar to the 'token field' predicate, but rather indicates how important a word is in a document given a corpus of files. 

Based on Bilenko's research, we've found that the TF/IDF predicate is one of the best for identifying similar blocks.

## Learning good blocking rules for given data
Once you've given dedupe some training input, it will use it to find the best blocking rules to match your data. 

### Disjunctive Blocking

### Greedy algorithm
Since we would like to consider an large number of possible ways of blocking, we use a greedy algorithm, particularly [Chvatal's Greedy Set-Cover algorithm](http://www.cs.ucr.edu/~neal/Papers/Young08SetCover.pdf).