Path: `config/pre_app_config.dart` 

The pre-app configuration is called before running the flutter app. It contains actions that provide state that needs to be awaited before the app runs. When adding your own actions here make sure that they are not time-consuming because that will increase the app load time resulting in bad UX.

For less important actions that don't need to be awaited see `config/post_app_config.dart` 

The current pre-app config executes the following actions:

- Initializes widgets binding
- Configures Firebase
- Initializes loggers:
  - Console logger _(except in production)_
  - File logger _(except in production)_
  - Firebase logger
- Sets up the service locator
- Initializes UserManager
- Initializes PreferencesHelper which holds your settings state