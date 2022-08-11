Here are some examples of using the OLAPScript objects for various App Script tasks.

## Extracting a Subset of a Sheet

Suppose you have a sheet containing customer data with user-friendly column names, 
and you want to extract a subset that contains only the address data for a single ZIP code.
You can do this using the `select` and `where` operations:

```js
function testNarrow(sourceName, targetName) {
  const app = SpreadsheetApp;
  const ss = app.getActiveSpreadsheet();
  const source = ss.getSheetByName(sourceName))
  var target = ss.getSheetByName(targetName);
  if (target == null) {
    target = ss.insertSheet(targetName);
  }
  Table.fromSheet(source)
       .select([
        {expr: new RefExpr("Customer Name"), as: "Name"}, 
        {expr: new RefExpr('Address Line 1'), as: 'addressLine1'}, 
        {expr: new RefExpr('Address Line 2'), as: 'addressLine2'}, 
        {expr: new RefExpr('City'), as: 'city'}, 
        {expr: new RefExpr('ZIP'), as: 'ZIP'},
      ])
      .where(new FuncExpr((zip, param) => zip == param, [new RefExpr('ZIP'), 10036]))
      .toSheet(target);

}
```

Here is what happens:

* The `fromSheet` method takes the original sheet and turns it into an `OLAPScript` `Table`;
* The `select` method takes an `Array` of `Objects`, each of which has an expression (`expr`) and an name (`as`);
* The `where` method takes a predicate expression `FuncExpr` that returns `true` for the rows that should be kept;
* the `toSheet` method then overwrites the target with the `Table` contents.

You can then use the new table for further processing, such as driving a targeted mail campaign.