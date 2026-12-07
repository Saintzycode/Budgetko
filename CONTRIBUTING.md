# Contributing

Thanks for wanting to help. BudgetKo is a small local-first finance app
and the bar for a change is that it works, `flutter analyze` is clean,
and it matches the structure already in place.

## Getting set up

Follow [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md). The short
version:

```sh
flutter pub get
dart run build_runner build
flutter analyze
flutter test
```

## Before you open a pull request

- `flutter analyze` reports no issues.
- `dart run build_runner build` has been run if you touched the schema.
- Existing tests pass, and new behaviour has a test where it is cheap to
  add one — see [docs/TESTING.md](docs/TESTING.md).
- Screenshots for anything visual.

## What a good change looks like

**Follow the layers.** Screens render state and forward intent. Database
access happens in a DAO, exposed through a provider in
`lib/data/repositories/providers.dart`. A widget should never open the
database itself.

**One folder per feature.** New screens go in `lib/features/<name>/`.
Shared widgets go in `lib/core/widgets/`, but only once a second screen
actually needs them — do not pre-emptively generalise.

**Respect the generated files.** Never edit
`lib/data/database/app_database.g.dart`. Change the annotated source and
regenerate.

**Keep the UX quiet.** The app deliberately has no success snackbars;
reactive providers already reflect changes. Errors still surface. If your
change feels like it needs a "Saved!" toast, it probably does not.

**Document public API.** `///` doc comments on anything another
developer would call, following the style in
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Schema changes

Migrations are additive and must never destroy user data. Bump
`schemaVersion`, add the migration step, register new tables in both
`@DriftDatabase` and the relevant `@DriftAccessor`, regenerate, and
update `BackupService` if the table participates in backup.

## Commit messages

Write what changed and why, not a list of files. "Fix the nav bar
highlight" is less useful than explaining that the pill filled the whole
bar and read as a panel. Look at `git log` for the tone the project
uses.

## Reporting bugs

Open a GitHub issue with the Flutter version, the device, the steps to
reproduce and what you expected. For crashes, the stack trace is worth
more than a description of the screen.
