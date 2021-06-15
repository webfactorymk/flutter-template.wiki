The app is configured with a UserManager that handles a single logged-in user from a centralized place.

### User model

Feel free to change the user model to match your app. Currently, we use the UserCredentials wrapper:

`UserCredentials`
- `User` - holds user info
- `Credentials`- holds token and refresh token

### User manager service

- Stores the logged-in user on the device
- Notifies listeners of user changes
- Provides login/logout/update/refresh/deactivate actions

_Feel free to add your custom user actions in UserManager_

### User state UI automation

The app UI is configured to automatically react to user changes (see `AppRouterDelegate`)
- will navigate to the home screen upon login
- will navigate to the login screen on logout or session expiry upon 401 HTTP code when token refresh fails (see `UnauthorizedUserHandler` and `UnauthorizedUserException`)
- will load any saved user from disk and navigate to home or login screen accordingly

### UserEventHook

The user hooks offer a mechanism for other components to receive updates on important user events: 
- postLogin: called when the user explicitly logs in [^1]
- postLogout: called when the user explicitly logs out [^2]
- onUserLoaded: called when the user, if any, is loaded from disk when the app starts
- onUserUpdatesProvided: provides user updates stream

This separates concerns when a component needs to perform an action based on a user event. For example, initialize and destroy user scope or set up Firebase. When using hooks the other components don't need to depend on UserManager or be contained and called from UserManager, which makes your code cleaner.

For user hooks in action, see: `UserScopeHook` and `FirebaseUserHook`


***


[^1]: Not to be confused with subsequent app launches with a logged-in user.

[^2]: Not to be confused with session expiry.