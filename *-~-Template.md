# Request Configurations

<ins>Required</ins>

<ins>Options</ins>

<ins>Returns</ins>: `response.data.sheet_json` includes sheetId and other info about your new sheet.

<ins>__NOTE__</ins>: You can create keys after creating a sheet.


# Example

```javascript
gasup.X.X({
  sheetName: "A Cool Default Sheet"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```


----
<ins>Required</ins>
- __sheetId__ ("string")
- __sheetName__ ("string")
- __keys__ ( [array] indexes("strings") )
- __rowId__ ("string")
- __row__ ( {object} key("string") & value("string") )
- __appendTo_ ( "string"("top" or "bottom". Default is "bottom" ) )
- __cells__ ( "string" in A1 notation form, example("D2:F3") )
  - Optional format ("string" of comma separated start/end cell numbers, example "2,4,2,3"(equal to "D2:F3") )
- __value__ ( [array] of [arrays] indexes("strings") )

<ins>Options</ins>: _no options_
<ins>Options</ins>
- __sheetId__ ("string")
- __sheetName__ ("string")
- __keys__ ( [array] indexes("strings") )
- __type__ ( "string"("table" or "grid" only. Default is "table") )

<ins>Returns</ins>: `response.data.sheet_json` includes sheetId and other info about your new sheet.

<ins>__NOTE__</ins>: You can create keys after creating a sheet.


