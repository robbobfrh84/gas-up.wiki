Authentication for GAS Up is simplified down to three different levels. These are set with the Google Sheet's `gasup.config` object in the App Script Editor. 
- `public`: all CRUD requests from the client are allowed
- `single_user`: A password for requests to go through is required. But, specific pages / requests can be made public. 
- `users`: Or, sheets with unique password requirements. ⚠️ NOTE: This feature is still under development.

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
bla bla ball 
```javascript
gasup.config = { 
  gsheetName: "🕵️ Private Single User App 🕵️",
  gas_up_metadata: { type: "single_user" }, 
  // ... ~
}
```

# Users [ ...🏗 Work In Progress 👷... ]
Handling multiple users in a GAS Up app is still being developed. 🧐 Check back soon for updates ✨!