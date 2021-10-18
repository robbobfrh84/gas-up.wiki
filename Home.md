# GAS Up Documentation

Welcome to our wiki! 

Here, you'll find the complete GAS Up documentation for modifying Google Sheets with a client-side `gasup` javascript library. 
- The API is structured so that the Google Sheets behave like a Simple database.
- This consists of the following __scopes__: [gsheet](#gsheet-), [sheet](#sheet-), [keys](#keys-), [row](#row-), [cells](#cells-).
- See ["Setting started"](https://github.com/robbobfrh84/gas-up/wiki/getting-started) for a guide to setting up a google sheet and your front-end code to use GAS Up!
- See ["Summery of requests"](https://github.com/robbobfrh84/gas-up/wiki/Summary-of-request) for a quick reference to the API.

### For an example, here is a request to create a new sheet. 
```javascript
gasup.read.sheet({
  sheetId: "2039567170"
})
  .then( response => console.log(response.data) )
```
This `response` will return a javascript object with an array of rows with individual ids.

