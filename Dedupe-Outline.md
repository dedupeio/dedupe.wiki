Journalists, academics, and businesses work hard to get big masses of data because we want to know what people or organizations are doing. Unfortunately, once we get the data, we often can't answer our questions, because we can't tell who is who.

In much real-world data, we do not have a way of absolutely deciding whether two records, say `John Smith` and `J. Smith` are referring to the same person. If this is campaign contribution data, did a `John Smith` give two donations or did `John Smith` and maybe `Jane Smith` give one contribution apiece?

Sometimes we feel pretty confident about deciding. For example, we would be pretty confident that the following two records are the about the same person.

    first name | last name | address                   | phone   |
    --------------------------------------------------------------
    bob        | roberts   | 1600 pennsylvania ave.   | 555-0123 |
    Robert     | Roberts   | 1600 Pensylvannia Avenue |          |




As governments and organizations amass enormous datasets and open them to the public, businesses and researchers enjoy a unique opportunity to understand our society and build products based on that insight. Unfortunately, just because we have lots of data does not mean that we can use it. Big data is often full of duplicates and lacks unique identifiers for easy record linkage. Current methods of deduplicating and linking records are expensive or slow, or both. This limits the scope of analysis and applications possible for city governments, not-for-profit service providers, the urban planning and design industry and small businesses. We are building a free, open-source library for fast, accurate deduplication and linkage of records, which will remove a significant barrier to the opportunities of big data.


* [Matching records](Matching)
* [Making smart comparisons](Blocking)
* [Grouping duplicates](Clustering)
* [Choosing a good threshold](Precision-Recall)