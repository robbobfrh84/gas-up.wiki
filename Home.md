# GAS Up Documentation

Welcome to our GAS Up Documentation!

☕️ Here, you'll find a guide for setting up a Google Sheet with the GAS Up API🚀, and a complete documentation for modifying Google Sheets with the `gasup` javascript library.

- The API is structured so that the Google Sheets behave like a Simple database.
- This consists of the following __scopes__: gsheet, sheet, keys, row, cells.
- See [Setting started](https://github.com/robbobfrh84/gas-up/wiki/getting-started) for setting up a google sheet and your front-end code to use GAS Up!
- See [Summery of requests](https://github.com/robbobfrh84/gas-up/wiki/Summary-of-request) for a quick reference to the complete API.
- See [Special "in-sheet" triggers](https://github.com/robbobfrh84/gas-up/wiki/Special-%22in-sheet%22-triggers) for a quick reference to the complete API.


### Example of client-side `gasup` library setup.
- Add the library in the head of your `index.html` file
```html
  <script src="https://github.com/robbobfrh84/gas-up/blob/master/client/Gasup.js"></script>
```
- Instantiate GAS Up library within your Javascript code. 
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

