# Configuration

BudgetKo has no server and therefore no server configuration. Everything
configurable lives on the device, in two places: `pubspec.yaml` for build
and dependency settings, and `shared_preferences` for user settings.

## Build configuration

| Setting | Where | Value |
| --- | --- | --- |
| App version | `pubspec.yaml` `version` | `2.2.0+2` |
| Dart SDK constraint | `pubspec.yaml` `environment` | `>=3.0.0 <4.0.0` |
| Lints | `analysis_options.yaml` | `package:flutter_lints/flutter.yaml` |
| Assets | `pubspec.yaml` | `assets/android/` |
| Application id | `android/app/src/main/AndroidManifest.xml` | `com.example.budgetko` |

The application id is permanent once the app is first published, so
decide the final id before an upload. See [SECURITY](SECURITY.md) for the
remaining release blockers.

## User settings

All of these live in `shared_preferences`. Keys are defined as constants
in `lib/data/repositories/providers.dart` and the notification service.

| Key | Type | Meaning |
| --- | --- | --- |
| `onboarding_complete` | bool | Whether onboarding has been finished |
| `profile_username` | String | Display name chosen during onboarding |
| `monthly_income` | double | Monthly income, used for savings rate |
| `monthly_budget` | double | Total monthly spending target |
| `budget_carryover_enabled` | bool | Whether unused budget rolls into the next month |

Notification toggles are read through the `NotifKeys` constants: a
master switch, overspend alerts, a daily summary with its hour and
minute, and separate switches for recurring, goal and quick-add events.

### Clearing data

The Danger zone in Settings wipes activity tables and resets these
preferences, which returns the app to a genuine first launch: onboarding
runs again and the greeting is dropped. Wallets and categories are kept,
because they are the structure the user organised their money into.

## Database schema

Schema version 6. Each version adds an additive migration in
`AppDatabase.migration`; none of them destroys user data.

| Version | Change |
| --- | --- |
| 2 | `image_path` on savings goals |
| 3 | App notifications table |
| 4 | `priority` column on savings goals, copied out of the overloaded `icon` column |
| 5 | Goal contribution ledger |
| 6 | Ledger backfill for goals that predate it |

## Backup format

`BackupService` writes a versioned JSON document with `format`,
`schemaVersion`, `exportedAt`, arrays for wallets, categories,
transactions, goals, recurring entries and notifications, and a
`settings` object carrying the profile name, monthly income and budget,
rollover and every notification toggle.

Restore validates the document against `kBackupSchemaVersion` before
touching the database, then performs the wipe and reinsert inside a
single transaction. Local image paths are dropped on restore because the
files do not survive an app reinstall.

Changing the format requires bumping `kBackupSchemaVersion` and keeping
the old reader working.

## <!-- VERIFY: Android release configuration -->

The signing configuration in `android/app/build.gradle.kts` currently
uses the debug keystore, and `android:allowBackup` is not disabled in the
manifest. Both are confirmed by reading the files, but the decision on
whether to change them for a Play release is a product call, not
something the repository can answer.
