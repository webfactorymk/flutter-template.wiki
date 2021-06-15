## Colors

Path: `resources/colors`

Define your app's color palette here. 

Example:

<img src="https://github.com/webfactorymk/flutter-template/blob/main/diagrams/color_palette.png" alt="Color palette example" width="600">


## Styles	

Path: `resources/styles`

Keep your reusable app styles here. See `text_styles.dart` for some example TextStyles.


## Theme

Path: `resources/theme`

Toggle between light and dark theme. 

`app_theme.dart` contains theme configurations:

- themeLight() will provide ThemeData object light theme with customized colors used from ColorPalette
- themeDark() will use the default dark ThemeData object - ThemeData.dark()
- the `setCommonThemeElements` method contains common theme configuration to all themes	

To change the theme at runtime use the `ThemeChangeNotifier` methods:

- toggle theme
- set dark theme
- set light theme
- get theme mode