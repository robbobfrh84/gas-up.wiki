Authentication for GAS Up is simplified to three levels. These are set with the Google Sheet's `gasup.config` object in the App Script Editor. 
- [`public`](#public) : All CRUD requests from the client are allowed (default)
- [`single_user`](#single-user) : A password for requests to go through is required. But, specific pages / requests can be made public. 
- [`users`](#users) : Or, sheets with unique password requirements. ⚠️ NOTE: This feature is still under development.

### How it works (🌿...A bit in the weeds here...🌿)
- NOTE: If you are just creating a public app. This is just background and no action is required. 

When a new GAS Up sheet is created (example: creating a copy of **GAS Up starter**), a [DeveloperMetadata](https://developers.google.com/apps-script/reference/spreadsheet/developer-metadata) object called `gas_up_metadata` is checked for. 
- *If* that object doesn't exist AND no metaData Objects exits (This will not work if metadata is already present in the Google Sheet)... 
- **Then**, a DeveloperMetadata object is created from the `gasup.config.gas_up_metadata` object found in the Apps Script of you google sheet.

To see and modify this object, with your Google Sheet open, select: Extensions > Apps Script and find the `code.gs` (should be open open by default). 
- If you change this `gas_up_metadata` object, you'll need to run a special command to "rebuild" the object. 
  - See: `metaData.gs` in the Apps Script Editor
- This will be required when creating and modifying a `single_user` or `users` authenticated app. See either of those sections below for more info.

# Public
If your GAS Up app was created by generating your client-side code from an example (like: GAS Up starter) this `gasup.config` object, its `gas_up_metadata` value area already set and generated✅. Meaning, your `public` app is ready to rock 🎸 !
- However, if you are building your app from scratch. You will need to add this config with the gas_up_metadata value. And run the `rebuild_gas_up_metadata` function in your Apps Script Editor's `metadata.gs` file to "set" your app as public. 

Here's an example of how a `gas_up_metadata` value is expected to _exactly_ look within the gasup.config object in your `code.gs` file...
```javascript
gasup.config = { 
  gsheetName: "😎 Cool Public App 😎",
  gas_up_metadata: { type: "public" }, 
  // ... ~
}
```

# Single User
To make a single user app, we'll need to change our type and add a password to our `gas_up_metadata` object, rebuild that object and add the password to the client-side for requests to be authenticated. We can also allow for specific requests and pages to be public. The following steps will walk you through how to do this by example. Starting with a new **GAS Up Starter** Google Sheet.
- Start by copying a new version of the [GAS Up Starter](https://docs.google.com/spreadsheets/d/1uY1mA1tUGRR8kxuc9QdSL1u1ScNvhUvsidAd2yIEFz0/edit#gid=310584182) Google Sheet. 
- Now, downloading the client-side "GAS Up Starter" example: Extensions > GAS Up > Web app example > GAS Up starter
- Open your **Apps Script Editor** by selecting the Extensions tab and then **Apps Script**
- The default page should be `code.gs` and there you'll see a `gasup.config` file that looks something like this (with probably a few other values). For our case, we're just interested and will ONLY be modifying the `gas_up_metadata` in this example...
```javascript
gasup.config = { 
  gas_up_metadata: { type: "public" }, // 🚨 TO BE CHANGED later...
}
```

At this point, your app is set to public and all requests will be allowed. So, now, let's modify the `gas_up_metadata` to be a "single_user" app and require a `password` for all requests to be full-filled.
```javascript
gasup.config = { 
  gas_up_metadata: { 
    type: "single_user",
    password: "12345"
  }, 
}
```
- And, Save your changes in the Apps Script Editor! 💾

Now, and, this is VERY Important to remember, WHENEVER changing the gas_up_metadata. 
- We. Need. To. Rebuild. The. Metadata. 

To do that, open the file `metadata.gs` in your Apps **Script Editor**
- You'll see a few functions here, we want to now run `rebuild_gas_up_metadata` 
- To do that, find the dropdown tab that allows you to select which function to run. 
- Select: `rebuild_gas_up_metadata`, then press the **> Run** button!

<img width="918" alt="Screen Shot 2022-03-15 at 8 56 13 AM" src="https://user-images.githubusercontent.com/15821138/158420796-64c60d46-85d1-406f-bbce-89a87329d206.png">

Hurray!🥳 You're now ready to add a password to your client side to get access to your sheet!
- Open the .html you downloaded before. 
- Now, you should get a `password not found` error when selecting **[ Read Google Sheet ]**

Now, lets add the password to the client code...
- Find where you create the gasup class in javascript
- Should look like `const gasup = new Gasup({ deployId, id, app: { name: "My GAS Up App"} })`
- Now, we need to modify this to add the password, to look like this...
```javascript
const gasup = new Gasup({ deployId, id,
  app: {
    name: "My GAS Up App",
    password: "12345"
  }
})
```
- YES, you can add this to the `gasup` object at any point. Making it an addition at any point, So the user can add it in the browser!
- BUT, for this example we'll just put it into the gasup.app directly. 

When you save and open the modified `.html` file, you'll get access to your app like it's public again!

### Adding publicRequests to `single_user` GAS Up app. 
If we want to protect our Google Sheet, but also allow "some" pages or requests to pass publicly, we can do so by creating a `publicRequests` value for our `gasup.conifg.gas_up_metadata` object. 
- Back in our App Script Editor, we can modify our config object to add public requests to look like this...
```javascript
gasup.config = { 
  gas_up_metadata: { 
    type: "single_user",
    password: "12345",

    publicRequests: [ // ⭐️ Public requests allowed without password!
      { request: "read",  scope: "gsheet" },
      { request: "read",  scope: "sheet", sheets: [
        { sheetName: "test_table", sheetId: "476568141" },
      ]},
    ],

  }, 
}
```
- 🚨 REMEMBER! We. Need. To. Rebuild. The. Metadata. 
- the `publicRequests` value is an array and each index allows for a specific request to pass. 
- Now... let's go through each publicRequest from above.

1st index: 
```javascript
{ request: "read",  scope: "gsheet" },
```
- This allows the read gsheet request to pass. 
- This only gives some basic info about all the sheets in the Google Sheet. 

2nd index: 
```javascript
{ request: "read",  scope: "sheet", sheets: [
  { sheetName: "test_table", sheetId: "476568141" },
]},
```
- for `scope` sheet requests, we need to include a `sheets` array with a list of all sheets allow to be requested without a password. 
- this must be done for each scope (as we will see in the 3rd index)
- 🚨NOTE: It's important to remember that the sheetName AND sheetId MUST match! Otherwise, you'll get an error when requesting that page, even with a password. So be careful here...

....

At this point, the only other scope handled is `sheet`. Row and cell are not specified into an auth flow. You may find yourself just wanting to make a new page for specific rows to have more complicated authenticated values... like a page_hit_counter. 

 



# Users 
### [ ...🏗 Work In Progress 👷... ]
Handling multiple users in a GAS Up app is still being developed. 🧐 Check back soon for updates ✨!