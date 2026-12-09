# AGENTS.md — Calendar Offline

Code navigation for the agent. DSH automatically loads this file into the context of
every session in this repository — don't study the project from scratch, start here.

## Overview

Calendar Offline (`com.asivers.mycalendar`) is an offline calendar: Kotlin + Jetpack Compose,
a single `:app` module, one Activity. **Fully offline** — do not add network dependencies
without an explicit request from the user.

## Non-obvious source layout

- Code lives in `app/src/main/java/` (Kotlin `.kt` files inside the `java` source set).
  The `app/src/main/kotlin/` directory is essentially empty — don't look there.
- Protobuf schemas: `app/src/main/proto/` (`SavedNotes.proto`, `SavedSettings.proto`,
  `AdditionalInfo.proto`), generated into `build/generated/source/proto/`.
- Resources: `app/src/main/res/`; translations — `app/src/main/assets/translations/<locale>.json`;
  holidays — `app/src/main/assets/holidays/`.

## Architecture

- `MainActivity.kt` (package root) — the only Activity. Hosts `Scaffold`,
  `SettingsHeader`, and switches screens via `ViewShownInfo` / `ViewShown`
  (`MONTH`, `YEAR`, `DAY`, `SETTINGS`). There is no navigation library — everything is manual.
- `SchemeContainer` — aggregates the `countryHoliday`, `translation`, `color`, and `size`
  schemes, passed to every screen.
- Settings and data are stored via protobuf + DataStore (`utils/proto/` — read/write,
  `serializers/` — serializers).

## Package map (`app/src/main/java/com/asivers/mycalendar/`)

| Path | Contents |
|---|---|
| `MainActivity.kt` | Entry point, screen switching, schemes |
| `composable/day/` | Day screen: `DayView`, notes (`InputNote`, `NotesSection`, `ExistingNotes`), alarms |
| `composable/month/` | Month screen: `MonthView`, `MonthCalendarGrid`, `DayWithNoteMark` |
| `composable/year/` | Year screen: `YearView`, `YearCalendarGrid` |
| `composable/settings/` | `SettingsView`, `SettingsDropdown`, `SettingsHeader` |
| `composable/dialog/` | Dialogs: permissions, `WhatsNewDialog`, `PrivacyPolicyDialog` |
| `composable/dropdown/` | Month/year pickers (`SelectMonthDropdown`, `SelectYearDropdown`) |
| `data/` | Models: `NoteInfo`, `MutableNoteInfo`, `MonthInfo`, `DayInfo`, `HolidayInfo`, `SchemeContainer` |
| `enums/` | `ViewShown`, `NoteMode`, `WeekendMode`, `WeekNumbersMode`, `Country`, `ExistingLocale`, `UserTheme`, `SettingsParam`, etc. |
| `constants/` | `UiConstants`, `Fonts`, `schemes/` (default sizes/colors) |
| `utils/date/` | Date logic: `MonthInfoUtils`, `WeekNumbersUtils`, `DayInfoUtils` |
| `utils/notification/` | Notifications and permissions: `PermissionUtils`, `ExactAlarmUtils`, `NotificationChannelUtils` |
| `utils/proto/` | Protobuf read/write: `SavedNotesReadUtils`, `SavedNotesModifyUtils`, `SavedSettingsUtils` |
| `utils/` (root) | `TranslationUtils`, `ColorUtils`, `VersionUtils`, `NoteIdUtils`, `ViewChangeUtils` |
| `receivers/` | `AlarmReceiver` |
| `serializers/` | `SavedNotesSerializer`, `SavedSettingsSerializer`, `AdditionalInfoSerializer` |

## Build and tests

```bash
./gradlew assembleDebug        # debug APK
./gradlew assembleRelease      # release APK
./gradlew bundleRelease        # AAB for Google Play
./gradlew test                 # unit tests (JUnit)
```

Unit tests: `app/src/test/java/...` (`WeekNumbersUtilsTest`, `NoteInfoTest`, `ExactAlarmUtilsTest`).
`minifyEnabled = false` in release; there is no signing in `build.gradle.kts`.

## Conventions

- `versionCode` and `versionName` are edited only in `app/build.gradle.kts` and must match
  (currently `20` / `"20"`).
- Release artifacts (APK/AAB) do not go into git — keep them outside the repository.
- Add new strings to all 9 locales in `assets/translations/` (en is the default).
