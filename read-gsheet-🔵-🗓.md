# Request Configurations

<ins>Required</ins>: Only that the gasup SDK is initialized with the google sheet __id__.

<ins>Options</ins>: _no options_

<ins>Returns</ins>: `response.data.sheets` includes an array of all sheet's info.


# Example

```javascript
gasup.read.gsheet()
  .then( response => console.log(response) )
  .catch( error => console.log(error) )
```

### Example response
```
{
  "gas_up_request": "Valad request",
  "request": "read",
  "scope": "gsheet",
  "your_queryString": "request=read&scope=gsheet&id=1TAvI5bdjD3NkC1ZJmuBaYfB7us4tJ6dehbhDmp3ujYY&",
  "data": {
    "id": "1TAvI5bdjD3NkC1ZJmuBaYfB7us4tJ6dehbhDmp3ujYY",
    "message": "Successfully read gsheet",
    "name": "Copy of Dev - GAS Up Starter 🟡",
    "sheets": [
      {
        "sheetName": "*GAS Up Root",
        "sheetId": 1614842129,
        "sheet_json": {
          "sheet_metaData": {
            "type": "table"
          },
          "state": {}
        }
      },
      {
        "sheetName": "A new sheet🥳",
        "sheetId": 54498041,
        "sheet_json": {
          "sheet_metaData": {
            "type": "table"
          },
          "state": {}
        }
      }
    ]
  }
}
```