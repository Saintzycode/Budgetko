# Testing

## Current state

The repository contains the Flutter template's `test/widget_test.dart`
and nothing else. There is no meaningful coverage yet. Treat this page
as the plan the project intends to follow rather than a description of
what exists.

## Choose the cheapest layer that gives confidence

- **Unit tests** for pure logic and state transitions. No widgets, no
  database, no plugins.
- **Widget tests** for rendering, interaction and navigation wiring.
- **Integration tests** for flows that need a real device, such as local
  notifications or the file picker.

Do not assert on private methods or exact widget-tree shape; assert on
observable behaviour.

## Where the unit tests should go first

The app keeps its maths in pure functions precisely so it can be tested
without rendering anything. These are the highest-value targets:

| Module | What to test |
| --- | --- |
| `core/gamification/savings_stats.dart` | XP and level thresholds, the streak's Monday-based week boundary and its tolerance for a week with no deposit yet, milestone ordering |
| `core/budget/budget_status.dart` | Rollover arithmetic, over-budget and near-budget thresholds |
| `core/insights/spending_insights.dart` | Trend direction, day-of-week aggregation, empty-input behaviour |
| `core/backup/backup_service.dart` | `validate` rejecting newer schemas, malformed JSON, missing fields |
| `core/utils/goal_progress.dart` | Zero target returns 0 rather than `NaN` |

These functions take plain values, so the tests need no fixtures beyond
a list of records.

```dart
test('a zero target yields zero progress, not NaN', () {
  expect(goalProgress(500, 0), 0);
});

test('a streak survives a week with no deposit yet', () {
  // Deposits in the two previous weeks, none this week.
  final stats = buildSavingsStats(
    contributions: [
      deposit(DateTime.now().subtract(const Duration(days: 8))),
      deposit(DateTime.now().subtract(const Duration(days: 15))),
    ],
    totalSaved: 0,
  );
  expect(stats.weekStreak, 2);
});
```

## Widget tests worth having

Once the unit layer is covered, the flows that break in practice are the
ones this project has already had to fix:

- The add-goal sheet requires a name before Next enables.
- Clear all data returns the app to onboarding.
- Quick Add keeps the save bar stationary while the keyboard opens.
- The goal card renders the milestone pips and the achievement banner at
  100 percent.

Inject the clock and the database where determinism matters, prefer
small fakes over large mock graphs, and use `addTearDown` for any file or
subscription a test creates. Prefer `pumpUntil`-style bounded waiting
over `pumpAndSettle` where an animation or timer never settles.

## Running

```sh
flutter test                 # whole suite
flutter test test/unit       # one directory, once it exists
flutter test --coverage      # with the coverage package installed
```
