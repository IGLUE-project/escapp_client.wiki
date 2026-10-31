# Installation

Escapp client can be easily integrated into any client-side web application. No package manager or build process is required.

## 1. Download Escapp client

Download the files from the [`dist` directory](https://github.com/IGLUE-project/escapp_client/tree/master/dist) of the Escapp client GitHub repository.

Copy the contents of this directory into your web application, preserving the directory structure.

## 2. Include Escapp client

Include the Escapp client CSS and JavaScript files in your HTML page:

```html
  <link rel="stylesheet" href="dist/escapp.css">
  <script src="dist/escapp.js"></script>
```

Make sure the file paths match the location of the Escapp client files in your application.

## 3. Initialize Escapp client

Initialize Escapp client by passing a configuration object to the `ESCAPP` constructor:

```javascript
const ESCAPP_CLIENT_SETTINGS = {
  endpoint: "https://escapp.es/api/escapeRooms/YOUR_ROOM_ID",
  linkedPuzzleIds: [1],
  imagesPath: "./images/",
  rtc: false
};

const escapp = new ESCAPP(ESCAPP_CLIENT_SETTINGS);
```

The `endpoint` and `linkedPuzzleIds` settings depend on the escape room configured in Escapp:

- **`endpoint`** specifies the Escapp API endpoint corresponding the escape room.
- **`linkedPuzzleIds`** specifies the puzzles to which the web application is linked. An application can be linked to zero, one, or multiple puzzles. Puzzles are identified by their order in the escape room: `1` refers to the first puzzle, `2` to the second, and so on. For example, `[1]` links the application to the first puzzle, while `[]` indicates that the application is not linked to any puzzle.

The **`imagesPath`** setting specifies the path to the image assets used by Escapp client.

The remaining settings control the desired behavior of Escapp client and can be customized according to the application's requirements.

For a complete list of available configuration options, see [Configuration settings](https://github.com/IGLUE-project/escapp_client/wiki/Configuration-settings).

The constructor automatically initializes the library.

## 4. Validate the participant

After initialization, you can validate the participant using the `validate()` method:

```javascript
escapp.validate(function(success, erState) {
  if (success) {
    console.log("Participant validated");
    console.log("Escape room state:", erState);
  } else {
    console.log("Validation failed");
  }
});
```

A participant is considered validated when they have been successfully authenticated and authorized, and their participation in the escape room has been verified.

Once validation is successful, your application receives the current state of the escape room through the `erState` parameter. You can then use Escapp client to check and submit puzzle solutions and access other features. For details about the structure of the `erState` parameter, see the [Escapp REST API Documentation](https://github.com/IGLUE-project/escapp/wiki/REST-API-Documentation).

For more information about the available methods, see [JavaScript API](https://github.com/IGLUE-project/escapp_client/wiki/JavaScript-API).

## Example Application

The Escapp client repository includes a sample web application that demonstrates how to integrate and use the library.

The example covers participant validation and authentication, escape room state management, puzzle solution checking and submission, custom dialogs, notifications, and animations.

You can explore its source code in the [`site` directory](https://github.com/IGLUE-project/escapp_client/tree/master/public/site) of the repository.