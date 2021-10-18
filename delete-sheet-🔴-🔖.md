# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")

<ins>Options</ins>: __no options__  

<ins>Returns</ins>: `response.data` includes confirmation about your deleted sheet.


# Example

```javascript
gasup.delete.sheet({
  sheetId: "2039567170"
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```

