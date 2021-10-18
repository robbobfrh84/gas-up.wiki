# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")
- __row__ ( {object} key("string") & value("string") )

<ins>Options</ins>
- __appendTo_ ( "string"("top" or "bottom". Default is "bottom" ) )

<ins>Returns</ins>: `response.data.row` includes confirmation and return of the row created.


# Example

```javascript
gasup.create.row({
sheetId: 
  sheetId: "2039567170",
  row: {"name":"Bob","color":"cornflowerblue"}
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
