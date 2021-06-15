### Localization
	* Official documentation: https://flutter.dev/docs/development/accessibility-and-localization/internationalization
	* Make sure pubspec.yaml contains:
		- flutter_localizations
		- intl package
		- And generate set to true 
	* To configure the localization tool add l10n.yaml file in the root directory of the Flutter project
	* Current l10n.yaml configuration: 		
		- arb-dir: assets/l10n
		- template-arb-file: app_en.arb
		- output-localization-file: app_localizations.dart
	* Add .arb file for every locale you want to add in the app and translate all strings in that file 
		- Example: app_mk.arb for Macedonian language
		- Directory for .arb files: assets/l10n
	* Template .arb file is set to: app_en.arb
	* To generate all the localizations only run your app
	* All generated localizations are in:
		- output-localization-file: app_localizations.dart
	* Add localizationsDelegates and supportedLocales in your App widget
	* Usage:
		- import 'package:flutter_gen/gen_l10n/app_localizations.dart'; // add this line
		- AppLocalizations.of(context)!.helloWorld
