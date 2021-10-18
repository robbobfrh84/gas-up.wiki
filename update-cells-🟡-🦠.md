# Request Configurations

<ins>Required</ins>
- __cells__ ( "string" in A1 notation form, example("D2:E4") )
  - Optional format ("string" of comma separated start/end cell numbers, example "2,4,2,3"(equal to "D2:E4") )
- __value__ ( [array] of [arrays]( indexes("strings") ) )

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data.value` 2D array of cells new values.


# Example

```javascript
gasup.update.cells({
  sheetId: "1145125780",
  cells: "2,4,2,3",
  value: [["x","y","z"],["1","2","3"]]
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
