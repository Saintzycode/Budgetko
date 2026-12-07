# Architecture

BudgetKo is a local-first personal finance app. There is no server, no
account and no synchronisation, which shapes every layer below: the
database is the source of truth, and everything else reads from it.

## Layers

Dependencies point inward. Widgets never touch the database directly.

```text
lib/
  features/    User-facing screens. One folder per screen.
  core/        Shared infrastructure any feature may use.
  data/        Database schema, DAOs and Riverpod providers.
  main.dart    Bootstrapping and the recurring-transaction sweep.
```

### `features/`

One folder per screen: `dashboard/`, `transactions/`, `goals/`,
`wallets/`, `categories/`, `recurring/`, `reports/`, `alerts/`,
`notifications/`, `settings/`, `onboarding/`, `splash/`. Each contains
its screen and the private widgets it needs. Screens render state and
forward user intent; business rules and data access stay out of the
widget tree.

### `core/`

Genuinely shared infrastructure only:

| Folder | Responsibility |
| --- | --- |
| `theme/` | Colours, text styles, shared containers |
| `router.dart` | GoRouter configuration, navigation shell, floating nav bar |
| `backup/` | JSON export and restore |
| `budget/` | Budget status and rollover computation |
| `gamification/` | Savings XP, levels, streak maths |
| `insights/` | Spending insight derivation |
| `notifications/` | Local notification scheduling and triggers |
| `utils/` | Formatters, icon maps, shared helpers |
| `widgets/` | Reusable widgets (confetti, HUD, prompt dialog, month picker) |

### `data/`

`database/app_database.dart` holds the Drift table definitions and the
DAOs. `database/app_database.g.dart` is generated — never edit it by
hand. `repositories/providers.dart` exposes Riverpod providers over the
DAOs.

## State management

Riverpod. Three patterns are in use:

- **`StreamProvider`** over a Drift `watch*` query for data that must
  stay live: transactions, wallets, categories, goals.
- **`FutureProvider`** for derived aggregates. Each one watches the
  transaction stream as well as its own query, so a write made outside
  the invalidation helper still recomputes the totals.
- **`StateNotifierProvider`** for small preference-backed state such as
  the monthly budget and the profile name.

`invalidateTransactionAggregates` is the single place that invalidates
derived providers after a write. Prefer calling it over invalidating
individual providers, because the reactive providers make it redundant
but harmless.

## Navigation

GoRouter with a shell route. `AppShell` owns the `Scaffold`, the
floating nav bar and a 30-deep history stack that backs the hardware
back gesture. Quick Add records where it was opened from and returns
there on save.

The shell renders `widget.child` directly — deliberately not wrapped in
an `AnimatedSwitcher`, because that would build the incoming `Navigator`
while keeping the outgoing one alive, which strands `InheritedWidget`
dependents.

## Persistence

Drift over SQLite, schema version 6. Tables: wallets, categories,
transactions, savings goals, recurring transactions, notifications and
a goal-contribution ledger.

- Migrations are additive and versioned in `AppDatabase.migration`.
- Wallets and categories are structure; transactions, goals, recurring
  entries, notifications and contributions are activity. Clearing data
  wipes activity and keeps structure.
- Preferences (`shared_preferences`) hold small settings only: the
  monthly income and budget, the profile name, notification toggles and
  the onboarding flag.

## Key flows

**Recording a transaction.** Quick Add validates locally, inserts
through `TransactionsDao`, sweeps any due recurring items, then calls
`invalidateTransactionAggregates`.

**Funding a goal.** `addToGoal` updates the goal and appends a row to
the contribution ledger in the same call. XP, streaks and milestones are
all derived from that ledger by pure functions in `core/gamification/`.

**Backup.** `BackupService` serialises tables and settings to a
versioned JSON document. Restore validates the payload, then wipes and
reinserts inside one database transaction, so a corrupt file cannot
leave a half-empty database.

## Design decisions

- **Local first, no account.** No network calls. Data leaves the device
  only when the user exports it.
- **Rollover is computed, not stored.** Changing the rollover setting
  reinterprets existing data instead of migrating it.
- **Gamification maths is pure.** `core/gamification/savings_stats.dart`
  is a set of functions over the ledger, which makes it testable without
  rendering anything.
- **Sheets own their controllers.** Dialogs use `TextPromptDialog`, which
  disposes its controller from its own `dispose`, because disposing one
  from the `showDialog` future races the route's exit animation.
