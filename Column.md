A `Column` object is a simple container for an `Array` of values (`data`).
It also has a `type` member that describes the type of the `data` (if known).

Columns can be combined into `Namespace`s, which are just `Objects that map names to `Columns.
All the `Columns in a `Namespace` should have the same `length`!