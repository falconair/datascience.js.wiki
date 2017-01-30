Take a look at R, Pandas, Julia and Spark's implementation of data frames. Most importantly, look at relational algebra based models.

### Operators on 'columns'
-Same as math on lists or vectors - map, filter, reduce + group by, cube, rollup, etc.

-Python or R style enhanced indexing? (might end up being abused)

-[Data Cube: A Relational Aggregation Operator Generalizing Group-By, Cross-Tab, and Sub-Totals] (https://arxiv.org/abs/cs/0701155)

### Operators on frame rows

-Same as sql tables - select..WHERE, group by, etc.

### Operators on frame columns

-Select..., python style enhanced indexing (so the list containing columns references can be indexed like any other list)
