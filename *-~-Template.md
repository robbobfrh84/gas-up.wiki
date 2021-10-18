## Request Configurations

<ins>Required</ins>
- __sheetName__ ("string")
- __sheetId__ ("string")

<ins>Options</ins>
- __type__ ("string"): "table" or "grid" only. Default is "table"
- __keys__ ([array] of "strings")

<ins>Returns</ins>: `response.data.sheet_json` includes sheetId and other info about your new sheet.
<ins>__NOTE__</ins>: You can create keys after creating a sheet.

## Basic Example

```javascript
gasup.X.X({
  sheetName: "A Cool Default Sheet"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```

