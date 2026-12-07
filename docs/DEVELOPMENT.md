# Development

## Everyday commands

```sh
flutter analyze                 # static analysis — expected clean before any push
dart run build_runner build     # regenerate Drift code after a schema change
flutter test                    # run the test suite
flutter run                     # run on a connected device
```

`flutter analyze` is the project's gate. It has been kept clean across
every change; do not merge a commit that reintroduces a warning.

## Layout conventions

- One folder per screen under `lib/features/<name>/`, with the screen
  and its private widgets.
- Imports are relative: `../../../../core/...` from a feature folder,
  `../...` inside `core/`.
- Shared widgets go in `lib/core/widgets/`. Anything two screens need
  belongs there rather than being duplicated.

## Dart style

The project follows Effective Dart. In practice this means:

- Doc comments use `///`, are proper sentences, and open with a single
  summary line. Never use `@param` or `@return` tags — weave them into
  prose.
- Document public API; skip private members unless the behaviour is
  genuinely surprising.
- Place doc comments before annotations such as `@override`.
- Do not restate the signature. A getter that returns a boolean starts
  with "Whether"; a method starts with a third-person verb.

```dart
/// Projects active recurring items onto a monthly figure.
///
/// Daily items count as thirty per month and weekly items as 4.33, so
/// the summary reflects a typical month rather than a fixed week count.
double monthlyEquivalent(RecurringTransaction r) { ... }
```

## Generated files

Never hand-edit `lib/data/database/app_database.g.dart` or any file
ending in `.g.dart`. Edit the annotated source in `app_database.dart`
and run `dart run build_runner build`. A hot reload will not pick up a
schema change — restart the session after regenerating.

## Changing the schema

1. Add or alter the table in `lib/data/database/app_database.dart`.
2. Register new tables in the `@DriftDatabase` annotation and in the
   relevant `@DriftAccessor` — a DAO cannot reference a table it does
   not declare.
3. Bump `schemaVersion` and add an additive migration step. Migrations
   never destroy user data.
4. Run `dart run build_runner build`.
5. If the table participates in backup, update `BackupService` for both
   export and restore.

## Adding a dialog with a text field

Use `TextPromptDialog`. It owns its controller and disposes it after the
route has fully torn down. Disposing a controller from the `showDialog`
future races the exit animation and throws
"A TextEditingController was used after being disposed".

If you need a context after doing asynchronous work that can rebuild the
calling widget, resolve the object you need — an `OverlayState`, a
messenger — *before* the await, and never look an `InheritedWidget` up
from a context that the work may have deactivated.

## Notification and messaging

Success snackbars were deliberately removed; only failures surface a
message. Do not add a "Saved" snackbar — the UI already reflects the
change through the reactive providers.
