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
If your GAS Up app was created by generating your client-side code from an example (like: GAS Up starter) this `gasup.config` object and it's `gas_up_metadata` value area already set and generated. Meaning, your `public` app is ready to rock 🎸 !
- However, if you are building your app from scratch. You will need to add this config with the gas_up_metadata value. And run the `rebuild_gas_up_metadata` function in your Apps Script Editor's `metadata.gs` file to "set" your app as public. 

Here's an example of how a gas_up_metadata value is expected to _exactly_ look within the gasup.config object in your `code.gs` file...
```javascript
gasup.config = { 
  gsheetName: "😎 Cool Public App 😎",
  gas_up_metadata: { type: "public" }, 
  // ... ~
}
```

# Single User
To make a single user app, we'll need to add a password to our gas_up_metaData object, rebuild that object and add the password to the client-side for requests to bee authenticated. We can also allow for specific requests and pages to be public. 
- Start with downloading the "GAS Up Starter" example: Extensions > GAS Up > Web app example > GAS Up starter
- 


```javascript
gasup.config = { 
  gsheetName: "🕵️ Private Single User App 🕵️",
  gas_up_metadata: { type: "single_user" }, 
  // ... ~
}
```

# Users 
### [ ...🏗 Work In Progress 👷... ]
Handling multiple users in a GAS Up app is still being developed. 🧐 Check back soon for updates ✨!