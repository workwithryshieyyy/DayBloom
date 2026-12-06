# DayBloom

DayBloom is a rule-based daily planning app built with Flutter and SQLite.

## Important connected behavior

- Creating or editing a task with a scheduled date and start time automatically creates or updates its linked Calendar time block.
- Changing the task schedule updates the linked block. Removing its scheduled date/time removes the linked block. Deleting the task removes its linked block.
- Tasks can repeat daily or on selected weekdays. A weekly task can select one or multiple weekdays.
- Calendar is the only schedule view. It supports editing a single repeated date without changing the rest of the series.
- Completing a linked task updates its corresponding scheduled block status.
- Progress shows the weekly garden, energy history, completed tasks, and focus activity without punctuality or attendance tracking.
- Appearance includes multiple color palettes and dark mode.

## GitHub APK build

The workflow is at `.github/workflows/build-apk.yml`. Push to `main` or `master`, or run it manually from GitHub Actions. It installs Flutter, resolves dependencies, analyzes the Dart project, runs tests, builds a release APK, and uploads `DayBloom-APK` as an artifact.

## Local development

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```
