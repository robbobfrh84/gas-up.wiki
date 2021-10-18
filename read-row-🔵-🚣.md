# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")
- __row__ ( {object} key("string") & value("string") )

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data.row` includes the requested row created.


# Example

```javascript
gasup.read.row({
sheetId: 
  sheetId: "2039567170",
  rowId: "r_MUF8p7lw_kuw4jwkx"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
