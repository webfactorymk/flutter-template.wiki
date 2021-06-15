This template supports multiple languages and in-app language change.

Official internationalization documentation: https://flutter.dev/docs/development/accessibility-and-localization/internationalization

## Dependencies (pubspec.yaml)

- `flutter_localizations`
- `intl`
- Make sure generate set to true in pubspec.yaml

## Configuration

See the `l10n.yaml` file in the root directory of the Flutter project that configures the localization tool.

Current l10n.yaml configuration: 		
- arb-dir: assets/l10n
- template-arb-file: app_en.arb
- output-localization-file: app_localizations.dart

Add .arb file in `assets/l10n` for every locale you want to add in the app and translate all strings in that file.

Current locales:
- app_en.arb - English language (default)
- app_mk.arb - Macedonian language
	
To generate all the localizations just run your app or run in terminal `flutter pub run build_runner build --delete-conflicting-outputs`.

All generated localizations are in:
`output-localization-file: app_localizations.dart`

The localizationsDelegates and supportedLocales are set in the App widget (app.dart)

## Usage

    import 'package:flutter_gen/gen_l10n/app_localizations.dart';
    
    AppLocalizations.of(context)!.helloWorld
