## Quick context

This is a Flutter application (mobile + desktop + web) scaffolded in this repository.
Key facts an AI-assistant should know immediately:

- Entry point: `lib/main.dart` — it instantiates `MyApp` and sets `home: MainCustomPage()`.
- Main navigation is implemented in `lib/pages/maincustom.dart` using a BottomNavigationBar that switches between pages in `lib/pages/` (e.g. `newsfeed.dart`, `notification.dart`, `friends.dart`).
- UI pieces live in `lib/widgets/` (examples: `createpost.dart`, `storieslist.dart`, `storycard.dart`).
- Simple data models are in `lib/model/` (example: `story_model.dart`).

## How to run & test (platform-specific notes)

- Install Flutter and ensure `flutter doctor` passes. On Windows prefer running via the Windows runner or Android emulator.
- Fetch dependencies: `flutter pub get` (run from repo root).
- Quick debug on Windows: `flutter run -d windows`
- Run on Android (emulator or device): use Android emulator or device then `flutter run` or `flutter run -d <device-id>`; Android gradle wrapper is at `android\gradlew.bat` (Windows).
- Web: `flutter run -d chrome`
- Run tests: `flutter test` (there is a `test/widget_test.dart`).
- Static analysis: `flutter analyze` (project uses `analysis_options.yaml` and `flutter_lints`).

## Project-specific conventions & patterns

- Directory layout is conventional but opinionated within the project:
  - `lib/pages/` contains full-screen widgets (pages/screens).
  - `lib/widgets/` contains reusable UI components.
  - `lib/model/` contains simple data models.
  - Keep navigation/state local where possible — no global state-management package is present in `pubspec.yaml`.
- Bottom navigation is the primary navigation surface; `MainCustomPage` holds a `List pages` array (index-based switching).
- Assets: the app references assets under `asset/` (see `maincustom.dart` using `AssetImage("asset/profile/prof1.jpg")`) — update `pubspec.yaml` if you add assets.
- Lints: follow rules in `analysis_options.yaml`. The repo uses `flutter_lints`.

## Integration points & generated files

- Platform code and plugin registration are generated under `ios/`, `android/`, `linux/`, `windows/`, `macos/` — do not edit generated plugin registrant files unless you know the platform tooling.
- Android CI/automation should call `android\gradlew.bat` on Windows or `./gradlew` on unix hosts.

## Examples to reference when making edits

- To understand app start & theme: `lib/main.dart`.
- To see navigation & pages: `lib/pages/maincustom.dart` and `lib/pages/newsfeed.dart`.
- Common widgets: `lib/widgets/createpost.dart`, `lib/widgets/storieslist.dart`.
- Data model example: `lib/model/story_model.dart`.

## Non-obvious workflows / gotchas

- iOS/macOS builds require macOS host + Xcode. Don't attempt to build iOS on Windows.
- Generated files inside `ios/Runner`, `android/app/build/` and `build/` are ephemeral; they will change across Flutter versions.
- No CI config detected in repo root (no `.github/workflows/`); preserve local build steps in PR descriptions when changing platform code.

## Quick checklist for PRs

1. Run `flutter analyze` and `flutter test` locally (fast smoke tests).
2. Keep changes to platform folders minimal; document why you're changing generated code.
3. Reference the page/component files above in the PR description (helps reviewers locate UI logic).

If anything here is unclear or you want a deeper walkthrough (routing, adding unit tests, or setting up CI), tell me which area and I'll expand or iterate.
