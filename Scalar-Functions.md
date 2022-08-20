For convenience, the `Expr` class contains a number of pre-defined functions that match the SQL semantics of functions with the same name.

Unless otherwise noted, any `null` argument will produce a `null`result.

## Logical Functions

| Function  | Description |
| :-------- | :---------- |
| `and(a, b, ...)` | Nary AND    |
| `or(a, b, ...)`  | Nary OR.    |
| `not9a)` | Negation.   |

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
