For convenience, the `Expr` class contains a number of pre-defined functions that match the SQL semantics of functions with the same name.

Unless otherwise noted, any `null` argument will produce a `null`result.

## Logical Functions

| Function  | Description |
| :-------- | :---------- |
| `and(a, b, ...)` | Nary AND    |
| `or(a, b, ...)`  | Nary OR.    |
| `not(a)` | Negation.   |

## Comparison Functions

In SQL, comparing any value to `null` produces `null`, not `true` or `false`.
To treat `null`s as simple values, use the _distinct_ comparators.

| Function  | Description |
| :-------- | :---------- |
| `eq(a, b)` | Tests for equality. |
| `ne(a, b)` | Tests for inequality. |
| `lt(a, b)` | Tests for less than. |
| `le(a, b)` | Tests for less than or equal. |
| `gt(a, b)` | Tests for greater than. |
| `ge(a, b)` | Tests for greater than or equal. |
| `between(x, a, b)` | Tests whether `x` is between `a` and `b` (inclusive) |
| `isnotdistinct(a, b)` | Tests for equality, including `null`. |
| `isnotdistinct(a, b)` | Tests for inequality, including `null`. |
| `isnull(a)` | Tests for `null`. |
| `isnotdistinct(a)` | Tests not `null`. |

## Casting

Casting is essentially a mapping operation using the class as the function performing the cast.
For simple scalars such as `String` and `Number`, this is straightforward.
For more complex `Object`s such as `Array` and `Date` require special handling, 
but the `cast` function will handle them correctly. 

| Name  | Description |
| :---- | :---------- |
| `cast(v, t)` | Converts `v` to type `t`.  Note that this will throw for invalid casts. |

## String Functions

| Name  | Description |
| :---- | :---------- |
| `trim(s)` | Trims whitespace from both ends of the string. |
| `ltrim(s)`  | Trims whitespace from the left of a  the string. |
| `rtrim(s)`  | Trims whitespace from the right of a  the string. |

## Temporal Functions

| Name  | Description |
| :---- | :---------- |
| `now()` | Returns the current timestamp. |
| `today()`  | Returns the current date, expressed as a `Date` at midnight UTC. |
