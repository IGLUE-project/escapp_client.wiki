# JavaScript API

Escapp client provides a JavaScript API for interacting with Escapp and accessing additional features. The following table lists the main available methods, along with their parameters and descriptions.

To use these methods, first create an instance of Escapp client as described in the [Installation Guide](https://github.com/IGLUE-project/escapp_client/wiki/Installation).

| Method | Description |
|---|---|
| `validate(callback)` | Validates the participant and checks browser compatibility. The callback receives `success` and `erState`. |
| `isSupported()` | Checks whether the browser and required features are supported. |
| `isUserValidParticipant()` | Returns whether the current user is a valid participant in the escape room. |
| `isPreviewMode()` | Returns whether Escapp client is running in preview mode. |
| `submitPuzzle(puzzleId, solution, options, callback)` | Submits a solution for the specified puzzle. The callback receives `success` and `response`. |
| `checkPuzzle(puzzleId, solution, options, callback)` | Checks a solution for the specified puzzle without submitting it as solved. |
| `submitNextPuzzle(solution, options, callback)` | Submits a solution for the next puzzle linked to the application. |
| `checkNextPuzzle(solution, options, callback)` | Checks a solution for the next linked puzzle without submitting it as solved. |
| `getSolvedPuzzles()` | Returns an array containing the IDs of solved puzzles linked to the application. |
| `getUnsolvedPuzzles()` | Returns an array containing the IDs of unsolved puzzles linked to the application. |
| `getNextPuzzle()` | Returns the ID of the next puzzle to solve. |
| `getLastSolvedPuzzle()` | Returns the ID of the last solved puzzle. |
| `getLastSolution()` | Returns the solution of the last solved puzzle, if available. |
| `getAllPuzzlesSolved()` | Returns whether all puzzles linked to the application have been solved. |
| `retrieveState(callback)` | Retrieves the escape room state from Escapp. |
| `isERCompleted()` | Returns whether all puzzles in the escape room have been solved. |
| `isEREnded()` | Returns whether the escape room has been completed or its time limit has expired. |
| `reset(callback)` | Clears locally stored Escapp client data and resets user information. |
| `displayCustomDialog(title, text, extraOptions, callback)` | Displays a custom dialog. |
| `displayCustomEscappDialog(title, text, extraOptions, callback)` | Displays a custom dialog using Escapp styling. |
| `displayPuzzleDialog(title, text, extraOptions, callback)` | Displays a dialog for entering a puzzle solution. |
| `displayCompletionDialog(extraOptions, callback)` | Displays the escape room completion dialog. |
| `displayCustomNotification(text, extraOptions)` | Displays a custom notification. |
| `displayCustomEscappNotification(text, extraOptions)` | Displays a notification using Escapp styling. |
| `startAnimation(animation, time)` | Starts an animation, such as `"confetti"`. |
| `stopAnimation(animation)` | Stops an animation. |
| `getSettings()` | Returns the current Escapp client settings. |
| `getAppSettings()` | Returns the application settings defined by the escape room authors in Escapp, if any. |
| `registerCallback(callbackName, callbackFunction)` | Registers a callback for a supported event: `initCallback`, `onNewErStateCallback`, or `onErRestartCallback`. |
| `getStorage()` | Returns the application-specific local storage interface. |
| `getJQuery()` | Returns the jQuery instance used by Escapp client. |
| `encrypt(value, algorithm, options)` | Encrypts or hashes a value using the specified algorithm. |
| `addEscappSettingsToUrl(url)` | Adds Escapp client settings to a URL. |

For details about the structure of the escape room state (`erState`), see the [Escapp REST API Documentation](https://github.com/IGLUE-project/escapp/wiki/REST-API-Documentation).