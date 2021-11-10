# Request Configurations

<ins>Required</ins>
- __sheetName__ ("string")

<ins>Options</ins>
- __keys__ ([array] of "strings")
- __type__ ( "string" ("table" or "grid" only. Default is "table") )

<ins>Returns</ins>: `response.data.sheet_json` includes sheetId and other info about your new sheet.

<ins>__NOTE__</ins>: You can create keys after creating a sheet.


# Example with a default "table"-type sheet.

```javascript
gasup.create.sheet({
  sheetName: "A Cool Default Sheet"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```


# Example with __keys__ option to create a "table"-type sheet with 🔑 keys.

```javascript
gasup.create.sheet({
  sheetName: "A Cool Keys Sheet",
  keys: ["name","color"]
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```


# Example with __type__ option to create a ➕ "grid"-type sheet.

```javascript
gasup.create.sheet({
  sheetName: "A Cool Grid Sheet",
  type: "grid"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```

### Example response
```
{
  "id": "1ut8EMPxnhMEs2WDjDK9FJlg6m8CZHCRHnfrGcuW0tag",
  "sheetName": "table 1",
  "message": "Successfully created sheet",
  "sheetId": 1890276855,
  "sheet_json": "{\"sheet_metaData\":{\"type\":\"table\"},\"state\":{}}"
}
```
