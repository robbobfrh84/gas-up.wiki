### Overview
There are a few special GAS Up "magic words" and behavior for when you manually enter data into a GAS Up "table"-type sheet. 

### Create a new row 
Creating a new row to work with the GAS API is as simple as typing and entering a new value into an empty row. For example, let's say a key value of "name" exists in a sheet. Simply find an emptry row and type a name in the that rows column. Once [enter] is pressed, a rowId should be created in the new row where you entered the "name".

### `del`: Delete a row manually
When you want to delete a row within a "table"-type sheet. 
- Find the row you want to delete 
- Click to type in the "_Id" column
- type and enter `del` in that cell.

