
_Prerequisites: GAS Up uses Google Sheets and Google Apps Scripts, you'll need to have a Google gmail already setup._

# Create your very own "GAS Up Starter" sheet 
- Visit [GAS Up Starter](https://docs.google.com/spreadsheets/d/1uY1mA1tUGRR8kxuc9QdSL1u1ScNvhUvsidAd2yIEFz0/edit#gid=310584182) sheet link.
- Select: **__File__** > **__Make A Copy__** (You can rename the sheet after it's copied)

### Authenticate your Google Sheet
- After copied, select: **Add-ons**  >  **GAS Up Starter**  >  **Create \*Root sheet**   (NOTE: you may need to refresh browser if tab dosn't show at first)
  - On your first GAS Up operation, you'll need to authorize access to your sheet.
  - Make sure to look for the "advanced" button to allow access.
  - This is not as scary as it sounds. Since you created a copy, this is now your app, and you are giving yourself authorization to use your app 😜!

### Create a root sheet 
- After Authorized, select(again): **Add-ons**  >  **GAS Up Starter**  >  **Create \*Root sheet**
  - After the process finishes, look below to find the new tab *GAS Up Root.
  - This sheet has info about your sheets, Google Apps Script, and resources for your GAS Stack development 🏗 !

### Create a new GAS Up table and grid sheet.
- Select: **Add-ons** > **GAS Up Starter** > **Create sheet**. You'll now see both a **"Table"** and **"Grid"** option. 
- Selecting either option will allow you to crate and name a new GAS Up sheet. 
- For this example, let's create a "Table" sheet.

🚨 WARNING: you **MUST** create new sheets using the **GAS Up menu**, The API needs to "know" the sheet is a GAS Up sheet. 

## the GAS Up menu
The GAS Up menu, located in the Add-ons tab, consists of the following actions.
- **Create \*Root sheet** > Creates a "Table"-type sheet with some useful info about your GAS Up application.
- **Create Sheet** >
  - **Table** > The default sheet-type, behaves _like_ simple database with CRUD requests, keys and entries.
  - **Grid** > The other sheet option is more open-form. addressing the sheet directly, like a grid.
- **Web app examples** > 
  - **GAS Up Starter** > Generates a front-end starter app with ready-to-go client-side code configured to this sheet. Keep reading for more about this! 


----
# Create your client-side web app code 🚀
Now that you've created a few GAS Up sheets, we can generate some front-end code to start reading and updating your sheets!
- Select: Add-ons  > GAS Up Starter > Web app examples > GAS Up Starter and download your generated `gas-up-starter.html` file.

### Now, let's see what this app does!
Opening the HTML file you just downloaded in your browser will show very ugly/raw webpage. But, this webpage is connected to your google sheet! You now have a sample of a few requests to build-in: [read gsheet](https://github.com/robbobfrh84/gas-up/wiki/read-gsheet-%F0%9F%94%B5-%F0%9F%97%93), [create sheet](https://github.com/robbobfrh84/gas-up/wiki/create-sheet-%F0%9F%9F%A2-%F0%9F%94%96), [read sheet](https://github.com/robbobfrh84/gas-up/wiki/read-sheet-%F0%9F%94%B5-%F0%9F%94%96) and [create row](https://github.com/robbobfrh84/gas-up/wiki/create-row-%F0%9F%9F%A2-%F0%9F%9A%A3) 
- NOTE: for `read sheet` and `create row` you'll need get your sheet's ID. 
  - You can press the "Read Google Sheet" button on your web app and find the `sheetid` in the response textarea(example: `1356728355`).
  - This can be found at the end of the url when you have the sheet's tab selected in your Google Sheet. 

The app simple just shows you the returned javascript object. But as a front-end developer, you'll now have all the data you need to make this duckling 🐥 a swan 🦢!

NOTE: Remember, the sheet you're attempting to modify from the client-side **must** be a "table"-type sheet. 

---- 

OK Bob note... 
- good so far. BUT we do need to mention how... 
- 1. you need to create table sheets, 
- 2. manual operations
- Let's keep this short, and that could be tricky... you just need to really stop a user from accidently manually creating a sheet and thinking they can modify it, and trying to modify the welcome sheet. Youre erros are good, but ya, know. people don't read errors. 


 
