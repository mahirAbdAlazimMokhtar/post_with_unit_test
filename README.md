# Testing a Flutter remote data source

A focused example of testing JSON conversion without sending a live HTTP request. The [test](test/datasources/remote_datasource_test.dart) uses Mockito to replace the network service and Dio to represent the response.

## Run the test

Use a Flutter SDK compatible with the Dart constraint in [pubspec.yaml](pubspec.yaml). For the app, start an emulator or connect a device.

```sh
git clone https://github.com/mahirAbdAlazimMokhtar/post_with_unit_test.git
cd post_with_unit_test
flutter pub get
flutter test test/datasources/remote_datasource_test.dart
```

The [generated mock](test/datasources/remote_datasource_test.mocks.dart) is included. If you change the [network service](lib/core/service/network_services.dart), regenerate the mock with `dart run build_runner build`.

## What the test checks

1. Create five [PostModel](lib/model/post_model.dart) instances and convert them to maps.
2. Stub the posts request with a Dio response containing the maps and HTTP status 200.
3. Call `getPosts()` on the [remote data source](lib/datasources/remote_datasource.dart) and compare its result with the original list.

This covers the success path. A separate fixture with literal JSON would also catch mistakes shared by serialization and deserialization. Timeout, malformed payload and server error cases remain untested here.
