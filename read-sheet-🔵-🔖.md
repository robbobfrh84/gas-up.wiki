# Request Configurations

<ins>Required</ins>
  - __sheetId__ ("string")

<ins>Options</ins>: __no options__  

<ins>Returns</ins>: `response.data` includes all keys and rows of the sheet.  


# Example

```javascript
gasup.read.sheet({
  sheetId: "2039567170"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```

