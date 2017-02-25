This library is getting out of hand, just do the algos and don't try to build a relational database in js (not yet)


***


Take a look at R, Pandas, Julia and Spark's implementation of data frames. Most importantly, look at relational algebra based models.

### Creation
DataFrame([[col1],[col2],[col3]],[name1, name2, name3])
DataFrame.loadHTTP("source")


### Operators on 'columns'
-Same as math on lists or vectors - map, filter, reduce + group by, cube, rollup, etc.

-Start with ES6's built in functions, are more really needed?

-Look at other libraries: D3, underscore, haskell's prelude

-Python or R style enhanced indexing? (might end up being abused)

-[Data Cube: A Relational Aggregation Operator Generalizing Group-By, Cross-Tab, and Sub-Totals] (https://arxiv.org/abs/cs/0701155)

### Operators on frame rows

-Same as sql tables - select..WHERE, group by, etc.

### Operators on frame columns

-Select..., python style enhanced indexing (so the list containing columns references can be indexed like any other list)

***
### Library usage
    let df = new DataFrame([col1, col2, col3], {names:["name","age","gender"], types:["string","int","male|female"]})

### Library design
    function DataFrame(columns, opts){
        let columns_ = columns;
        let col_names_ = opts.names || null;
        let col_types_ = opts.types || null;
    }
