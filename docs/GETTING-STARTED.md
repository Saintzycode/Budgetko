# Getting started

## Prerequisites

- Flutter 3.x with Dart 3 (the project targets `sdk: '>=3.0.0 <4.0.0'`)
- Android SDK and a device or emulator
- Windows is the current development host

## Install and run

```sh
git clone https://github.com/Saintzycode/Budgetko.git
cd Budgetko
flutter pub get
dart run build_runner build
flutter run
```

`build_runner` generates the Drift database code, so it has to run at
least once before the app will compile. If generation complains about
conflicting outputs, use
`dart run build_runner build --delete-conflicting-outputs`.

The first launch runs onboarding: the app asks for your name, your
monthly income, a monthly budget target and notification preferences.
None of these are sent anywhere; they are stored on the device.

## First things to try

- **Quick Add** — the centre button in the floating nav bar. It is a
  calculator: type an amount, pick a category and wallet, then save.
  The app asks whether you want a note.
- **Wallets** — add one from the presets (GCash, PayMaya, BDO, BPI,
  GoTyme Bank, MariBank) or name your own.
- **Goals** — create a savings target, then contribute to it. Progress
  earns XP and the streak counter tracks weeks with a deposit.

## Building a release APK

```sh
flutter build apk --release
```

The output lands in `build/app/outputs/flutter-apk/app-release.apk`.
Note that the release build is currently signed with the debug key, so
it is fine for sideloading but cannot be published to Google Play. See
[SECURITY](SECURITY.md) for the full list of pre-release items.

## Troubleshooting

**`Target of URI doesn't exist: 'package:budgetko/...'`** after pulling
— generated files are committed, but a clean clone that skipped
`flutter pub get` will not resolve them. Run `flutter pub get`, then
`dart run build_runner build`.

**Kotlin incremental compilation errors on build** — the pub cache and
the project live on different drive roots, which Kotlin's incremental
compiler cannot relativise. Gradle falls back to non-incremental
compilation and the build still succeeds. Add
`kotlin.incremental=false` to `android/gradle.properties` to silence it.

**Launcher icon does not update after a logo change** — launchers cache
icons aggressively. Uninstall the old build first.
