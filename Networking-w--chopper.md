Networking w/ chopper
In this project we use http client generator for Dart - [chopper](https://pub.dev/packages/chopper)

# Setup
Chopper library is already set, it is used for getting tasks and authentication of users.

Implemented services:
- TasksApiService
- UserApiService
- UserAuthApiService

`HttpApiServiceProvider` will configure `ChopperClient` and all services used.
Feel free to change this configuration as you need.

More information on getting started with chopper and how to use `ChopperService` class you can find [here](https://github.com/lejard-h/chopper/blob/master/getting-started.md).

## Authenticator
`RefreshTokenAuthenticator` is already implemented, this feature will detect 401 response code and will try to refresh the user token if possible. If the token is refreshed successfully  it will repeat the already failed API call with the new token and if if fails to refresh the token for some reason exception will be thrown.

With `RefreshTokenAuthenticator` you can `interceptRequest` and `interceptResponse`.
 
## Converters
`JsonTypeConverter` is custom converter that is used in this project. 
### Usage <br>
<strong>To use the custom `JsonTypeConverter` you must register converters for all json serializable models.</strong>

`ResponseToTypeConverter` is another custom converter which will help you avoid awaiting for the API result wrapped in Response object instead it will convert it to the type that you will expect your API to return.

## Interceptors
- `AuthInteceptor` - adds authorization header
- `ErrorInterceptor` - will parse errors
- `HttpLoggerInterceptor` - uses `Log` instead of chopper logger
- `LanguageInteceptor` - adds preferred language header
- `VersionInterceptor` - adds the supported app version header
