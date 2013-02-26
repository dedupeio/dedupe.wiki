If you look at the following two records, you might think it's pretty clear that they are about the same person.

    first name | last name | address                   | phone   |
    --------------------------------------------------------------
    bob        | roberts   | 1600 pennsylvania ave.   | 555-0123 |
    Robert     | Roberts   | 1600 Pensylvannia Avenue |          |

However, I bet it would be pretty hard for you to explicitly write down all the reasons why you think these records are about the same Mr. Roberts. 

## Record Similarity
One way that people have approached this problem is by saying that records that are more similar
are more likely to be duplicates. That's a good first step, but then we have to precisely define what we mean for two records to be similar. 

The default way that we do this in Dedupe is to use what's called a string metric. A string metric is an way of taking two strings and returning a number that is low if the strings are similar and high if they are dissimilar. One famous string metric is called the Hamming distance. It counts the number of substitutions that must be made to turn one string into another. For example, `roberts` and `Roberts` would have Hamming distance of 0 because we have to substitute `r` for `R` in order to turn `roberts` into `Roberts`.  

There are lots of different string metrics, and we actually use a metric called the [Affine Gap Distance](Affine Gap Distance), which is a variation on the Hamming distance.

## Record by Record or Field by Field
When we are calculating whether two records are similar we could treat each record as if it was a long string. 

    record_distance = string_distance('bob roberts 1600 pennsylvania ave. 555-0123',
                                      'Robert Roberts 1600 Pensylvannia Avenue')

Alternately, we could compare field by field

    record_distance = (string_distance('bob', 'Robert') 
                       + string_distance('roberts', 'Roberts')
                       + string_distance('1600 pennsylvania ave.', '1600 Pensylvannia Avenue')
                       + string_distance('555-0123', ''))

The major advantage of comparing field by field is that we don't have to treat each field string distance equally. Maybe we think that its really important that the last names and addresses are similar but it's not as important that first name and phone numbers are close. We can express that importance with numeric weights, i.e.

    record_distance = (0.5 * string_distance('bob', 'Robert') 
                       + 2.0 * string_distance('roberts', 'Roberts')
                       + 2.0 * string_distance('1600 pennsylvania ave.', '1600 Pensylvannia Avenue')
                       + 0.5 * string_distance('555-0123', ''))



## Setting weights and making decisions

roberts 1600 pennsylvania ave. 555-0123',
                                      'Robert Roberts 1600 Pensylvannia Avenue')



## Problem of deciding when records are duplicates
## Idea of similarity or distances between strings
## Choosing a threshold
## Comparing field by field
## Problem of learning weights of fields
## Regularized logistic regression

