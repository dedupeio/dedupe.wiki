## Problem of combinatorial explosion
As it turns out, the brute-force approach for detecting duplicates is a pretty good solution. You just compare every record to everything else and you can expect to get to get very good [precision and recall](http://en.wikipedia.org/wiki/Precision_and_recall).

However, as our input data grows in size, the number of comparisons we need to make increases exponentially at On^2. De-duplicating 10k records would mean 100 million comparisons. De-duplicating 1 million records would mean 1 TRILLION comparisons. 

Computers today are fast, but not fast enough to do that many operations in a reasonable amount of time.

Thankfully, the dedupe library uses a trick called blocking to reduce the number of comparisons we need to make by over 99%.

## We'd like to only compare records that are true duplicates
First, we assume that most comparisons we would make are of records that are not even remotely similar. Chances are that given a record in a set of 10,000, at most there are only a few hundred that are even close. What we want to do is only find the records that are sort of similar and compare them while ignoring everything else.

## Blocking as approximation
We do this approximate matching by creating a set of rules that are easy to calculate than a full comparison. This could be something like "the first 3 characters are 'abc'" or "the word 'chicago' is present in the address field".

Dedupe tries a bunch of these rules out on your training data and figures out which ones fit the best. It then splits your data up in to a bunch of buckets (usually no bigger than a few hundred records) based on them. Once we've broken the problem down in to these smaller problems, n^2 is no longer a problem.

### Predicate type blocks
The simple examples given above are called predicate blocks. 

* __the first 3 characters are 'abc'__ is an example of a 'same three char start' predicate
* __the word 'chicago' is present in the address field__ is an example of a 'token field' predicate.

Others include:
* whole field (entire fields 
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