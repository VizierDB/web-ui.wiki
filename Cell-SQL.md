## SQL

![](https://vizierdb.info/assets/screenshots/SQLCell.png)

The SQL Cell executes a single SQL `SELECT` query, optionally saving the result as a new dataset.  

Vizier supports most SQL92 features except:
 - No `EXISTS`, `IN`, or single-valued expression queries
 - No Window queries

Any existing dataset available in Vizier can be referenced in a `FROM` clause.  All [SparkSQL functions](https://spark.apache.org/docs/2.4.0/api/sql/index.html), scalar and aggregate, are supported.