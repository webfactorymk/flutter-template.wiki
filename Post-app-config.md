Path: `config/post_app_config.dart` 

The post-app configuration is called after rendering the App widget.
Here you can add anything that is alright to be executed after the app is rendered because we do not want to make the initial load time of our app longer.

For example, here we run a test platform method to check if the platform comm is working, but only if the project flavor is **not** production.