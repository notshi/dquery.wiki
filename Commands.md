## Commands

You can more or less figure out what a query does by reading it like a sentence.  
And just like a sentence, you can write out a whole query in a single line as linebreaks in these examples are mostly for legibility purposes.

The following lists the most common SQL clauses and operators you can use to create queries.

| Commands | What it does |
| --- | ----------- |
| select | Picks fields that contain data of interest |
| from | For dQuery, this is usually `xson` |
| where | Limits the data set we are working with |
| and | Additional limits |
| or | Additional limits |
| not | Additional limits |
| like | Use with `%` or `_` |
| ilike | Use with `%` or `_` |
| as | Use this to name columns |
| in | Specifies multiple values |
| group by | Aggregates values across row |
| order by | Specifies sorting of results with option for `asc` or `desc` |
| limit | Limits the number of returned results |
| offset | Skips a given number of results |
| join | Get data from 2 or more tables |

## Select

Select specifies the kind of data we want to get.

Include column names that you wish to select from the table.  
Multiple column names are separated by a comma `,`.  

If column names are not provided, this defaults to an asterisk `*` which means everything. The valid values here depend on which tables you are querying.

The following lists the most common, but not all commands using Select.

| Commands | What it does |
| --- | ----------- |
| * | Returns full acitivity information, in their original order |
| count(*) | Returns a number of items |
| distinct | Returns a list of unique results |
| aid | Returns a list of identifiers |
| pid | Returns a list of publishers |

#### Examples
```sql
select distinct aid 
```
```sql
select * 
```

## From

Tables are where the data is stored and From specifies which tables to look at to get them.

For most queries, we are only looking at the `xson` table.  
The `xson` table includes the entire IATI activity elements, as well as non-standard attributes and extensions.

Multiple table names are separated by a comma `,`.  

For a full list of available tables in the database, please refer [here](https://github.com/devinit/D-Portal/blob/master/dstore/js/dstore_db.js#L48).  
For a full list of IATI acitivity elements, please refer [here](https://iatistandard.org/en/iati-standard/203/activity-standard/).

#### Examples
```sql
from xson
```
```sql
from location
```

## Where

At its most basic, Where is used to get data that fulfills a specified condition.  
For most queries, we do this by specifying the xpath of an element in `root`.  

Where can be combined with operators to get results based on more than one condition.  
Multiple column names are separated by a comma `,`.

| Operator | What it does |
| --- | ----------- |
| and | Returns data if all the conditions separated by And are TRUE |
| or | Returns data if all the conditions separated by Or are TRUE |
| not | Returns data if the condition(s) is NOT TRUE |
| in | Specifies multiple values, short for multiple Or conditions |
| between | Selects a range, start and end values included (values can be numbers, text, or dates) |
| like | Search for a specified pattern, case sensitive |
| ilike | Search for a specified pattern, case insensitive |


For Like and iLike, there are two wildcard options:

- The percent sign `%` for multiple characters.  
- The underscore sign `_` for a single character.


| Use | What it does |
| --- | ----------- |
| like `a%` | Finds data that starts with "a" |
| like `%a` | Finds data that ends with "a" |
| like `%aa` | Finds data that has "aa" within it |
| like `_a%` | Finds data that has "a" as the second character |
| like `a_%` | Finds data that starts with "a" and is at least 2 characters in length |
| like `a__%` | Finds data that starts with "a" and is at least 3 characters in length |
| like `a%s` | Finds data that starts with "a" and ends with "s" |



#### Examples
```sql
where root='/iati-activities/iati-activity' 
```
```sql
where root='/iati-activities/iati-activity/other-identifier' and xson->>'@type' = 'B1'
```
```sql
where root in ('/iati-activities/iati-activity/participating-org', '/iati-activities/iati-activity/transaction/')
```

## And

Adds additional limits to the current query to narrow the results.  

You can use the following operators to enhance a query.

| Operator | Description |
| --- | ----------- |
| = | Equal |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal |
| <= | Less than or equal |
| != | Not equal |
| <> | Not equal |
| is null | Find missing values |
| is not null | Ignore missing values |

#### Examples
```sql
and xson->>'@type' = 'B1'
```
```sql
and xson->>'/total-budget' IS NOT NULL
```

## Group by

When counting or adding up values, it is often neccesary to group columns with the same values.  
Multiple column names are separated by a comma `,`.

#### Examples
```sql
group by pid
```
```sql
group by xson->>'@role', xson->>'@type',
```

## Order by

This sorts the resulting data in ascending or descending order.  
Multiple column names are separated by a comma `,`.

The default order is in ascending order (low to high).

| Operator | Description |
| --- | ----------- |
| asc | Sorts in ascending order (low to high) |
| desc | Sorts in descending order (high to low) |

#### Examples
```sql
order by 2 desc
```
```sql
order by 1 asc, 3 desc
```
