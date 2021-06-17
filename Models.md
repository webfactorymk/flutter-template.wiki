
In this project you will find models already in use set as an example.

All models are annotated with `@immutable` and `@JsonSerializable()`

More information about JSON and serialization head to the [official documentation](https://flutter.dev/docs/development/data-and-backend/json).

### Add new model
When you add new model to generate all the code with build_runner please make sure you run this command in the terminal `flutter packages pub run build_runner build --delete-conflicting-outputs`

### Already added
In `model/user/` you will find:
- Credentials
- RefreshToken
- User
- UserCredentials

In `model/task/`:
- Task
- TaskEvent
- TaskGroup

In `model/task/api/`:
- CreateTask
- CreateTaskGroup

This models are already in use with the chopper implementation. If you use your models in combination with the current chopper implementation, `ResponseToTypeConverter` will help you convert chopper's result Response to BodyType.
More information about `ResponseToTypeConverter` head to our wiki page for [networking](https://flutter.dev/docs/development/data-and-backend/json).

Feel free to add more or delete any of the models as you need.
