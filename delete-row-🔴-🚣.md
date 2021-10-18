# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")
- __rowId__ ("string")

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data` includes confirmation of the deleted row.


# Example

```javascript
gasup.delete.row({
  sheetId: "2039567170",
  rowId: "r_MUF8p7lw_kuw4jwkx"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
