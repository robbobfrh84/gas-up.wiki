# GAS Up Documentation

Here, you'll find the complete GAS Up documentation for modifying Google Sheets with a client-side `gasup` javascript library. Also, you'll find a guide for setting up a Google Sheet with the GAS Up API to be read and modified from your front-end code!🚀
- The API is structured so that the Google Sheets behave like a Simple database.
- This consists of the following __scopes__: [gsheet](#gsheet-), [sheet](#sheet-), [keys](#keys-), [row](#row-), [cells](#cells-).
- See ["Setting started"](https://github.com/robbobfrh84/gas-up/wiki/getting-started) for setting up a google sheet and your front-end code to use GAS Up!
- See ["Summery of requests"](https://github.com/robbobfrh84/gas-up/wiki/Summary-of-request) for a quick reference to the API.


### Example of setting up the client-side `gasup` library.

```javascript
const deployId = "AKfycbx2I_khrgqjxp0mJWYhk46mm3q4HF_rKzlVap1EweR1A3V2ybvByhxxnbW1uROD2vdF"

const gasup = new Gasup({
  deployId: deployId
})
```


### Example of a request to __create__ a new __sheet__ 
```javascript
gasup.read.sheet({
  sheetId: "2039567170"
})
  .then( response => console.log(response.data) )
```
This `response` will return a javascript object with an array of rows with individual ids.

