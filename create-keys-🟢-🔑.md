# Request Configurations

<ins>Required</ins>
- __sheetId__ ("string")
- __keys__ ( [array] indexes("strings") )

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data` includes confirmation and list of current keys.


# Example

```javascript
gasup.create.keys({
  sheetId: "2039567170",
  keys: ["name","color"]
})
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```
