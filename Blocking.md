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

### Canopy type blocks
#### TFIDF

## Learning good blocking rules for given data
### Disjunctive Blocking
### Greedy algorithm