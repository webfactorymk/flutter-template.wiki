- Colors
    - Path: resources/colors
    - In the color_palette.dart file we created class ColorPalette with private’s constructor and palette of static colors for easier handling the colors in the app
    - In the color_palette.dart file you will also find converter for hexadecimal colors into Color instance

- Styles	
    - In resources/styles/test_styles.dart you will find different TextStyle constants objects that might be useful when developing your app using this template

- Theme
    - resources/theme/app_theme.dart
        - Here we added extension on ThemeData added setCommonThemeElements method to set 	visualDensity: VisualDensity.adaptivePlatformDensity
        - themeLight() will provide ThemeData object light theme with customized colors used from ColorPalette	
        - themeDark() will provide ThemeData object with calling the ThemeData.dark()
    - resources/theme/theme_change_notifier.dart
        - Use this ThemeChangeNotifier to:
            - toggle theme
            - set dark theme
            - set light theme
            - get theme mode

- Localization
    - resources/localization/l10n.dart 
        -  Here add all your supported locales as constants 
        -  Use getLocale to get the locale from language code
	
    - resources/localization/localization_notifier.dart
        - Use this LocalizationNotifier to:
            - setLocale
            - getLocale
            - celarLocale