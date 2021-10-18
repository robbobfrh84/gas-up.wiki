
## gsheet 🗓
- The highest scope level represents the entire google sheet. Only _read_ requests are available. Read sheets will return a summary of all sheets(tabs) within the google sheet.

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

| request   | required          | options      | Example      |
| --------- | ----------------- | ------------ | ------------ |
| 🟢 create    | sheetId, keys | - | [create keys](https://github.com/robbobfrh84/gas-up/wiki/create-keys-%F0%9F%9F%A2-%F0%9F%94%91) |
| 🔵 read      | sheetId | - | [read keys](https://github.com/robbobfrh84/gas-up/wiki/read-keys-%F0%9F%94%B5-%F0%9F%94%91) |


## row 🚣
- The data entries for a sheet table, names of values corrisponding with key row. Generated with a unique id. _All_ CRUD operations can be achieved on a row.

| request   | required          | options      | Example      |
| --------- | ----------------- | ------------ | ------------ |
| 🟢 create    | sheetId, row | appendTo | [create row](https://github.com/robbobfrh84/gas-up/wiki/create-row-%F0%9F%9F%A2-%F0%9F%9A%A3) |
| 🔵 read      | sheetId, rowId | - | [read row](https://github.com/robbobfrh84/gas-up/wiki/read-row-%F0%9F%94%B5-%F0%9F%9A%A3) |
| 🟡 update     | sheetId, rowId, row | - | [update row](https://github.com/robbobfrh84/gas-up/wiki/update-row-%F0%9F%9F%A1-%F0%9F%9A%A3) |
| 🔴 delete     | sheetId, rowId | - | [delete row](https://github.com/robbobfrh84/gas-up/wiki/delete-row-%F0%9F%94%B4-%F0%9F%9A%A3) |


## cells 🦠
- The cell scope can only be used on grid-type sheets, which are more free form and ridged. Due to the nature of the scope, only _read_ and _update_ requests are needed.

| request   | required          | options      | Example      |
| --------- | ----------------- | ------------ | ------------ |
| 🔵 read      | sheetId, cells | - | [read cells](https://github.com/robbobfrh84/gas-up/wiki/read-cells-%F0%9F%94%B5-%F0%9F%A6%A0) |
| 🟡 update     | sheetId, cells, value | - | [update cells](https://github.com/robbobfrh84/gas-up/wiki/update-cells-%F0%9F%9F%A1-%F0%9F%A6%A0) |