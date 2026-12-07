# Security

BudgetKo is local first. There is no account, no backend and no network
call, which sets the threat model: the asset to protect is the financial
data sitting in a SQLite file on a user-controlled device, and the main
risks are data leaving the device unintentionally and a corrupted
restore destroying it.

## What the design already does

- **No network.** There is no transport to secure and no credential to
  leak, because nothing is transmitted.
- **Restore is transactional.** A corrupt or truncated backup file is
  rejected before the database is touched, and the wipe-and-reinsert runs
  in one transaction, so a bad file cannot leave a half-empty database.
- **Minimal collection.** The app stores a name, amounts, dates and
  category assignments. Nothing else.
- **Preferences hold settings only.** The name, budget figures and
  notification toggles are preferences; no secret belongs there and none
  is stored.

## Open items before a Play release

These are confirmed by reading the repository, not speculation:

**The release APK is signed with the debug keystore.**
`android/app/build.gradle.kts` sets
`signingConfig = signingConfigs.getByName("debug")` with the template's
TODO still in place. Debug-signed builds cannot be published, and
switching to a real upload key later requires every existing user to
uninstall first, because Android treats a different signing key as a
different app. Generate and configure the keystore before the first
upload, not after.

**`android:allowBackup` is not disabled.**
Google's cloud backup can therefore copy the app's SQLite database and
preferences off the device. For a bank-statement-shaped dataset that is
a real exposure, and it directly contradicts the "your data never leaves
your device" claim in the store listing. Set `android:allowBackup="false"`
or provide a backup rules file that excludes the database.

**The application id is `com.example.budgetko`.**
Not a security issue on its own, but it is permanent after the first
upload and it identifies the app in every future report.

## Practices this project follows

- Validate anything crossing a trust boundary. For this app the
  boundaries are the backup file, the image picker and the platform
  channel that hands a saved file to Android's file picker.
- Keep authorisation and business rules where the data lives. With no
  backend, that means the device — and it is why the app makes no claim
  to protect against someone with unlocked physical access.
- Do not log sensitive values. `debugPrint` calls in `main.dart` report
  recurring sweep counts, never amounts or notes.

## Reporting

If you find an issue, open a GitHub issue rather than emailing. There is
no private disclosure channel yet because the app has no users to
protect; that changes the moment it ships.
