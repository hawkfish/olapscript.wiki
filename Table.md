The `Table` class is the object that does all the heavy lifting for OLAPScript. 
Each `Table` object has methods that implement various OLAP and data cleaning operations
and return a new table.

`Tables` are column-oriented, which means that all the data is stored column-wise.
Columnar layout is the preferred format for analytic workloads because 
it makes adding and deleting attributes simpler.

## Components

### Namespace

The main component of a `Table` is a `namespace` `Object` that maps names to `Column` objects.
`Columns` contain a data type and an `Array` of data values.

### Ordinals

The `namespace` is unordered, so there is also a `Array` of columns names called `ordinals`.
This ordering is used for writing `Tables` out in user-visible form.

### Selection

All the `Table` operations are implemented so as to reduce data copying and will often just change an internal list of rows 
called the `selection`. 
* When a `Table` is filtered, the result has the same data but a smaller `selection` list.
* When a `Table` is sorted, the result again has the same data, but the `selection` has been reordered.

## Operations

All the `Table` operations take an existing table as input and produce a new one as output.
This lets us create natural-looking data pipelines:

```js
Table.fromSheet(<source sheet>)
     .select(<expressions>)
     .unnest(<array column>)
     .fill(<column>, <default>)
     .where(<predicate>)
     .equiJoin(<Table>, <matching keys>)
     .groupby(<groups>, <aggregates>)
     .orderby(<ordering>)
     .limit(100)
     .toSheet(<target sheet>);
```

### fromSheet

Create a Table from a given Google App Script `Sheet`.

### fromRows

Create a Table from an `Array` of row `Object`s

### toSheet

Write a Table out to a given Google App Script `Sheet`.

### select

`select` creates a new `Table` from the current one by evaluating a list of expressions
`select ` is intended to look like the `SELECT` clause in SQL, but has less functionality.
For example, to implement aggregation you need to explicitly use the `groupby` operation.

### where

`where` filters the rows of a table using a single predicate expression.
`where` is intended to look like the `WHERE` clause in SQL, but has less functionality.
For example, it only applies filtering, so to implement a join, you need to explicitly use a join operation.

SQL also has filtering clauses for aggregate results (`HAVING`) and windowing results (`QUALIFY`),
but a filter is a filter, so `Table` has `having` and `qualify` methods that are just aliases for `where`.

### unnest

`unnest` takes a single column containing `Array` values and expands the values to be on separate rows.
Each new row contains all the other column values from the original row, plus one of the `Array` values.
This means that if an `Array` is empty, the row will be deleted.

### equiJoin

`equiJoin ` implements a relational equi-join, which is a join where all the predicates
are AND-ed and involve equality of key pairs, one from each table.
This is the most common kind of join, and is used for looking up data,
or connecting tables with primary/foreign key matches.

### groupby

`groupby` implements the aggregation operation (`GROUP BY` in SQL).
It takes a list of grouping expressions and a list of aggregation expressions.
Either list can be empty.

Aggregation expressions have an aggregate function at the top.
An aggregate function is a class name, and the class need to implement three methods:
* `constructor` - Creates the aggregation state. For `SUM` this would be a single `null` value.
* `update` - Update the state with a new value. For `SUM` this would add the value to the state.
* `finalize` - Convert the state to the output value. For `SUM` this would just return the state.

### orderby

`orderby` implement the `ORDER BY` operations from SQL.
It takes a list of ordering specifications, which have the structure:
* `expr` - An expression to sort on.
* `asc` - True (default) for ascending sort, false for descending.
* `nullsFirst` - True (default) to sort `NULL` values first; `False` to put them last.

`orderby` does not actually move the data, it just reorders the `Table` selection,
which greatly reduces data copying.

### limit

Implements the SQL `LIMIT`/`OFFSET` operation.
This reduces the number of rows to the given `LIMIT` count,
starting from the `OFFSET` position (default 1).

## Utilities

There are a number of utility methods attached to the class.

### Normalisation

Many of the argument types (especially expressions) have an overly complex structure at times.
To make it easier on the user, there are several methods that can infer missing parts of structures:

* `normaliseExpr` will expand single arguments to `Arrays and even convert anything without an `evaluate` method to a `ConstExpr`
* `normaliseBinding` will convert an expression to a binding by inferring the `as` from the `alias` and then normalise the expression itself.
* `normaliseAggr` performs normalisation on an aggregate function arguments and makes sure they are an `Array`.
* `normaliseOrder` converts expressions into ordering specifications with default values and normalises the expression. 