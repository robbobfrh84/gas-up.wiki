# GAS Up API Documentation

Welcome to our wiki! Here, you'll find the complete GAS Up client-side javascript documentation for modifying Google Sheets.
- The API is structured so that the Google Sheets behave like a Simple database.
- This consists of the following __scopes__...

### __gsheet__ 🗓
- The highest scope level represents the entire google sheet. where only _read_ requests are applied to return a summer of sheets(tabs) within the google sheet.

### __sheet__ 🔖
- The default __GAS Up__-type sheet acts like a table in a database, with a key row and ids for each entry. _All_ CRUD operations can be achieved on a table sheet.

### __keys__ 🔑
- The first row of a table sheet, which designates the name for the values of entries in that column. Keys can only be _created_ an _read_ with the api.

### __row__ 🚣
- The data entries for a sheet table, names of values corrisponding with key row. Generated with a unique id. _All_ CRUD operations can be achieved on a row.

### __cells__ 🦠
- The cell scope can only be used on grid-type sheets, which are more free form and ridged. Due to the nature of the scope, only _read_ and _update_ requests are needed.

**Requires**: [Gasup.js](https://github.com/robbobfrh84/gas-up/blob/master/client/Gasup.js) library file to be included in `<head>` of your .html file.

----

### Example Request
```javascript
gasup.read.sheet({
  sheetId: "2039567170"
})
  .then( response => console.log(response.data) )
```

This `response` will return a javascript object with an array of rows with individual ids.