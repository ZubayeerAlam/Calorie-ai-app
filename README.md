# cal_ai_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Firebase setup

The Firebase API keys are not stored in this repo (the config files contain the placeholder `YOUR_GOOGLE_API_KEY`).
To run the app, connect it to your own Firebase project:

```
dart pub global activate flutterfire_cli
flutterfire configure
```

This regenerates `lib/firebase_options.dart`, `android/app/google-services.json` and `ios/Runner/GoogleService-Info.plist` with your keys.
Do not commit those generated keys back to a public repo.
