# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data.keys` includes an array of all keys.


# Example

```javascript
gasup.read.keys({
  sheetId: "2039567170",
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
