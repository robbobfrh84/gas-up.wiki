# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")
- +(1 option)
  - NOTE: only 1 option can done per request.

<ins>Options</ins>
- __sheetName__ ("string")
- __type__ ( "string"("table" or "grid" only. Default is "table") )
  - NOTE: only sheet's that do NOT have a type can be updated. Once a type has been set, this API cannot change the type.

<ins>Returns</ins>: `response.data` includes confirmation about your updated sheet.

<ins>__NOTE__</ins>: You can create keys after creating a sheet.


# Update sheetName example

```javascript
gasup.update.sheet({
  sheetId: "2039567170"
  sheetName: "A NEW Sheet name!"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```


# Update type example

```javascript
gasup.update.sheet({
  sheetId: "2039567170"
  type: "table"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
