Expressions are a tree structure that can be traversed and evaluated.

## Methods

### evaluate

`evaluate` takes a `namespace` argument for looking up column references.
It returns a `Column` object containing the computed data.

### alias

Returns a default name for the column in case the user does not specify one.

## Classes

There are three expression classes:

### ConstExpr

`ConstExpr` represents a single constant value. 
When evaluated, it returns a `Column` containing multiple copies of the value.

### RefExpr

`RefExpr` represents a column reference. 
When evaluated, it just returns the named `Column` from the `namespace`.
If the column does not exist, it will throw a `ReferenceError`.

### FuncExpr

`FuncExpr` represents a function call.
It has a function and an `Array` of arguments (`args`).
When evaluated, it first evaluates its arguments and then applies the function to each argument set.
