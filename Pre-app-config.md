Here we will load/configure everything that is necessary to be done before we load the app.

- We make sure that widgets binding is initialized
- Initialize BlocEventsLogger 
- Configure Firebase
- Initialize loggers:
    - Console logger
    - File logger
    - And Firebase logger if needed
- Initialize UserManager and all UserEventHook hooks
- Initialize PreferencesHelper which will check for any stored preferences like preferred theme and language

The important thing to remember is that in this file you should only add the most needed configurations that are essential, because if you add anything else that can be executed after loading the app you will just increase the app loading time.