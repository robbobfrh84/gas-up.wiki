### Overview
There are a few special GAS Up "magic words" and behavior for when you manually enter data into a GAS Up "table"-type sheet. 

### Create a new row 
Creating a new `row` to work with the GAS API is as simple as typing and entering a new value into an empty row. For example, let's say the key `username` exists in a sheet. Simply find an empty row and type a name into that row's column. Once [enter] is pressed, a rowId should be created in the `_id` column in the new row where you entered the `username`.

### `del`: Delete a row manually
When you want to delete a row within a "table"-type sheet. 
- Find the row you want to delete 
- Click to type in the "_Id" column
- Type `del` into that cell, replacing the rowId completely.
- After a second or two, you should see the entire row clear. 

