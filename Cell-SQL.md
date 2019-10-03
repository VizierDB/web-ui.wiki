## SQL

![](https://vizierdb.info/assets/screenshots/SQLCell.png)

The SQL Cell executes a single SQL `SELECT` query, optionally saving the result as a new dataset.  

Vizier supports most SQL92 features except nested queries (`EXISTS`, `IN`, or single-valued expression queries; FROM-nested queries _are_ supported).  Any existing dataset available in Vizier can be referenced in the FROM clause.  All [SparkSQL functions](https://spark.apache.org/docs/2.4.0/api/sql/index.html), scalar and aggregate, are supported.