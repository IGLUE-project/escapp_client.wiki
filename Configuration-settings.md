# Configuration settings

Escapp client can be configured by passing a settings object to the `ESCAPP` constructor. The following table lists the available configuration settings.

| Setting | Default | Description |
|---|---|---|
| `endpoint` | `undefined` | Specifies the Escapp API endpoint associated with the escape room. The endpoint follows the format: `escappInstance/api/escapeRooms/:escapeRoomId/auth`, where `escappInstance` is the base URL of the Escapp instance and `:escapeRoomId` is the identifier of the escape room. |
| `linkedPuzzleIds` | `undefined` | Specifies the puzzles to which the web application is linked. An application can be linked to zero, one, or multiple puzzles, identified by their order in the escape room (starting at `1`). Only linked puzzles can be solved using Escapp client. The application will be notified of changes related to the linked puzzles. |
| `relatedPuzzleIds` | `linkedPuzzleIds` | Specifies the puzzles whose state changes are relevant to the application, including puzzles not directly linked to it. The application will be notified of changes related to any of the related puzzles, but it can only solve linked puzzles. |
| `requiredPuzzlesIds` | `undefined` | Specifies the IDs of prerequisite puzzles. No puzzle can be solved until all of these prerequisite puzzles have been solved. |
| `imagesPath` | `"/assets/images/"` | Specifies the path to the image assets used by Escapp client. |
| `preview` | `false` | Enables preview mode. |
| `silent` | `false` | Enables silent mode, suppressing certain interactions and notifications. |
| `notifications` | `false` | Enables Escapp client notifications. |
| `notificationsRanking` | `false` | Enables ranking-related notifications. |
| `rtc` | `true` | Enables real-time communication with Escapp. |
| `countdown` | `true` | Enables countdown notifications when notifications are enabled. |
| `restoreState` | `"REQUEST_USER"` | Controls state restoration. Possible values: `"AUTO"`, `"AUTO_NOTIFICATION"`, `"REQUEST_USER"` and `"NEVER"`. |
| `jQuery` | `false` | If set to true, Escapp client uses the existing global jQuery variable. |
| `user` | `undefined` | Specifies participant credentials through an object containing `email` and `token`. |
| `I18n.locale` | `undefined` | Specifies the interface language. If omitted, the language is determined automatically. |
| `I18n.defaultLocale` | `"en"` | Specifies the fallback language. |
| `I18n.availableLocales` | `["es", "en", "sr"]` | Specifies the available interface languages. |
| `I18n.locales` | `undefined` | Allows custom translations to be provided. |
| `browserRestrictions` | See source | Specifies minimum supported browser versions. |
| `browserRestrictionsDefault` | `true` | Enables the default browser compatibility restrictions. |
| `initCallback` | `undefined` | Callback associated with library initialization. |
| `onNewErStateCallback` | `undefined` | Callback invoked when a new escape room state is received. The updated state is passed as an argument. For details about the structure of the escape room state, see the [Escapp REST API Documentation](https://github.com/IGLUE-project/escapp/wiki/REST-API-Documentation). |
| `onErRestartCallback` | `undefined` | Callback invoked when the escape room is restarted. |

For an example of how to configure and initialize Escapp client, see the [Installation Guide](https://github.com/IGLUE-project/escapp_client/wiki/Installation).