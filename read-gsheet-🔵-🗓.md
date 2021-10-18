## Request Configurations

<ins>Required</ins>: Only that the gasup SDK is initialized with the google sheet __id__.

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data.sheets` includes an array of all sheet's info.


## Basic Example

```javascript
gasup.read.gsheet()
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```