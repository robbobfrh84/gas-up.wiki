# GAS Up Documentation

Welcome to our wiki! 

Here, you'll find the complete GAS Up documentation for modifying Google Sheets with a client-side  `gasup` javascript library. 
- The API is structured so that the Google Sheets behave like a Simple database.
- This consists of the following __scopes__: [gsheet](#gsheet-), [sheet](#sheet-), [keys](#keys-), [row](#row-), [cells](#cells-).
- See ["Setting started"](https://github.com/robbobfrh84/gas-up/wiki/getting-started) for a guide to setting up a google sheet and your front-end code to use GAS Up!
- ...?MAYBE > See ["Summery of requests"]() and make new page and move summery there?

### Here is an example of a request to create a new sheet. 
```javascript
gasup.read.sheet({
  sheetId: "2039567170"
})
  .then( response => console.log(response.data) )
```
This `response` will return a javascript object with an array of rows with individual ids.


----
# Summery of all requests

## gsheet 🗓
- The highest scope level represents the entire google sheet. where only _read_ requests are applied to return a summer of sheets(tabs) within the google sheet.

| request   | required          | options      | example      |
| --------- | ----------------- | ------------ | ------------ |
| 🔵 read | - | - | [read gsheet](https://github.com/robbobfrh84/gas-up/wiki/read-gsheet-%F0%9F%94%B5-%F0%9F%97%93) |


## sheet 🔖
- The default __GAS Up__-type sheet acts like a table in a database, with a key row and ids for each entry. _All_ CRUD operations can be achieved on a table sheet.

| request   | required          | options      | Example      |
| --------- | ----------------- | ------------ | ------------ |
| 🟢 create    | sheetName     | type, keys | [create sheet](https://github.com/robbobfrh84/gas-up/wiki/create-sheet-%F0%9F%9F%A2-%F0%9F%94%96) |
| 🔵 read      | sheetId       | - | [read sheet](https://github.com/robbobfrh84/gas-up/wiki/read-sheet-%F0%9F%94%B5-%F0%9F%94%96)
| 🟡 update    | sheetId, +(_1 option_) | type, sheetName | [update sheet](https://github.com/robbobfrh84/gas-up/wiki/update-sheet-%F0%9F%9F%A1-%F0%9F%94%96)
| 🔴 delete    | sheetId | - | [delete sheet](https://github.com/robbobfrh84/gas-up/wiki/delete-sheet-%F0%9F%94%B4-%F0%9F%94%96)


## keys 🔑
- The first row of a table sheet, which designates the name for the values of entries in that column. Keys can only be _created_ an _read_ with the api.

| request   | required          | options      |
| --------- | ----------------- | ------------ |
| 🟢 create    | id, sheetName, keys | - |
| 🔵 read      | id, sheetId | - |


## row 🚣
- The data entries for a sheet table, names of values corrisponding with key row. Generated with a unique id. _All_ CRUD operations can be achieved on a row.

| request   | required          | options      |
| --------- | ----------------- | ------------ |
| 🟢 create    | id, sheetId, row | appendTo |
| 🔵 read      | sheetId, rowId | - |
| 🟡 update     | sheetId, rowId, row | - |
| 🔴 delete     | sheetId, rowId | - |


## cells 🦠
- The cell scope can only be used on grid-type sheets, which are more free form and ridged. Due to the nature of the scope, only _read_ and _update_ requests are needed.

| request   | required          | options      |
| --------- | ----------------- | ------------ |
| 🔵 read      | sheetId, cells | - |
| 🟡 update     | sheetId, cells, value | - |
