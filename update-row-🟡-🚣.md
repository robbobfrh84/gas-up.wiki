# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")
- __rowId__ ("string")
- __row__ ( {object} key("string") & value("string") )
  - OR: __type__ ( {object} key("string") & value("string") )

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data.row` includes confirmation and return of the row updated.


# Example updating name in row

```javascript
gasup.update.row({
  sheetId: "2039567170",
  rowId: "r_MUF8p7lw_kuw4jwkx",
  row: { 
    name: "Bob Main" 
  }
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```

# Increment a cells value using the "increment" type request
- This example will add 1 to the age value for the specified rowId row. 

```javascript
gasup.update.row({
  sheetId: "2039567170",
  rowId: "r_MUF8p7lw_kuw4jwkx",
  row: { 
    increment: "age" 
  }
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
