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
- __row__ ( {object} key("string") & value("string") )

<ins>Options</ins>: _no options_
<ins>Options</ins>
- __sheetId__ ("string")
- __sheetName__ ("string")
- __keys__ ( [array] indexes("strings") )
- __type__ ( "string"("table" or "grid" only. Default is "table") )

<ins>Returns</ins>: `response.data.sheet_json` includes sheetId and other info about your new sheet.

<ins>__NOTE__</ins>: You can create keys after creating a sheet.


