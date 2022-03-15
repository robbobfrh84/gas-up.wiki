Authentication for GAS Up is simplified down to three different levels. These are set with the Google Sheet's `gasup.config` object in the App Script Editor. 
- `public`: all CRUD requests from the client are allowed
- `single_user`: A password for requests to go through is required. But, specific pages / requests can be made public. 
- `users`: Or, sheets with unique password requirements. ⚠️ NOTE: This feature is still under development.

### How it works 
When a new GAS Up sheet is created (example: creating a copy of **GAS Up starter**), a [DeveloperMetaData](https://developers.google.com/apps-script/reference/spreadsheet/developer-metadata) object called `gas_up_metadata` is checked for.  

# Public
bla bla ball 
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

# Users [ ...🏗 Work In Progress 👷... ]
Handling multiple users in a GAS Up app is still being developed. 🧐 Check back soon for updates ✨!