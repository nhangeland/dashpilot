# Agent guidelines

Read [README.md](./README.md) first: repo layout, building, and the contributing rules (small PRs, `[android]`/`[ios]`/`[dash-apps]`/`[bridge]` title prefixes). This file adds the conventions the apps follow, which you won't find written down anywhere else.

## Both apps stay aligned

`dashpilot-ios` (SwiftUI) and `dashpilot-android` (Compose) are the same app. A change to a screen, string, command or rule in one goes into the other in the same PR, unless a platform reason says otherwise; if one exists, state it in the PR. The iOS palette in `UI/Theme/DashTheme.swift` mirrors Android's `ui/theme/Color.kt`, so add a color to both.

## Design rules

The iOS app follows Apple's Human Interface Guidelines, and Android follows the matching Material rules. For a full audit, use the [hig-review skill](./.claude/skills/hig-review/SKILL.md).

- **Text size:** on iOS, use `.dashFont(size, weight:)`, not `.font(.system(size:))`. It keeps the design size at the default text setting and scales with Dynamic Type. On Android, use `sp`.
- **Touch targets:** at least 44 × 44 pt on iOS and 48 × 48 dp on Android (`minimumInteractiveComponentSize()` or `heightIn(min = 48.dp)`).
- **Color:** the app is always dark. Text and icons on the accent green use `dashOnAccent` / `OnAccentColor` (near-black, 8.3:1), never white (2.4:1). Body text needs 4.5:1. Use `dashTextSecondary` / `DarkColors.TextSecondary` on raised fills.
- **Accessibility:** every icon-only control gets a VoiceOver / TalkBack label. Toggles and pickers expose their selected state. Group a row into one element when it reads as one thing.
- **Car commands:** send through the shared path, so each one gets a haptic and an error message on failure (`CommandFeedback`). Anything that opens the car (doors, frunk) asks first and is disabled in gear, with the reason shown. Don't guess the car's state for a toggle: use two buttons (open/close) when the app can't read it.
- **Firmware-dependent features:** add a case to `FirmwareFeature` (both apps) with its first firmware version, and check support before you show or send it. Show the reason instead of hiding the control.
- **Safe areas:** keep content out of the Dynamic Island, notch, home indicator and camera cutout. Foldables such as iPhone Duo have no top inset; their status bar sits in a strip on the trailing side. On iOS, a `GeometryReader` with `.ignoresSafeArea()` reports zero insets: read them with `.onGeometryChange(for: EdgeInsets.self) { $0.safeAreaInsets }` on a view that respects them.
- **Navigation:** iOS shows the system tab bar in portrait and on foldables, and the custom side rail in landscape on other iPhones (`dashpilotApp.swift`). Screens use system titles and back buttons.
- **Strings:** new user-facing text goes in `Localizable.xcstrings` and `res/values/strings.xml`. Say in the PR if the de/hu translations are missing.

## Car data and DashKit

For any change to decoding, `CarState`, `VehicleControl` or automation settings, follow the [car-data skill](./.claude/skills/car-data/SKILL.md). Nothing checks these lists, and a missed entry reads 0.

- **Decoding** lives only in the DBC files and the two mappers in `bridge/car/cars/tesla.h`. Never parse bytes or match CAN ids in Kotlin or Swift. Each DBC exists twice, in the Android assets and the iOS resources: change both.
- **CAN subscriptions:** DashKit forwards only the ids the mapper reads in a probe run. Keep reads unconditional, and link the firmware PR if the firmware doesn't forward the message yet.
- **New `CarState` field:** append it after the last offset in `car_state.h`. Android reads the array by index, and `FIELD_COUNT` is hard-coded in Kotlin too.
- **Stored ids are frozen:** opcodes (taken from the firmware's `vehicle_control.h`), control ids, gesture values, `CarModel` ids and pref keys.
- **Automation settings** are saved, sent on change and re-sent on every connect, with one default, in both apps.

## App state and threading

- **One connection:** a single `ConnectionViewModel` owns the session. Tabs, rotation and previews must not reconnect. On Android it must never hold the Activity (convert to `applicationContext` before `launch`). `configChanges` keeps rotation from recreating the Activity, so test with a dark-mode or language change.
- **App-wide state** (`ControlsState`, `FirmwareFeatures`, `CommandFeedback`) is reset on teardown and link loss, so a stale "in gear" can't survive a reconnect.
- **Bluetooth:** Android runs one GATT operation at a time, so use the retry helpers in `DashKitBleManager`. On iOS, never call `VehicleControl.send` from a Bluetooth callback: it deadlocks on `queue.sync`.
- **iOS car data:** each view gets its own `dashStateStream()` in `.task`. Read `latestDashState` only in actions; in `body` it re-renders at 25 Hz.
- **Off screen, no work:** stop per-frame processing when its screen isn't visible. Keep formatting off the main thread.

## Files and builds

- **Edit `dash-apps/`, never the copies** the build syncs into the app folders (gitignored and overwritten). Regenerate web-compose's `widgets/_generated.*` with `node scripts/build-compose-widgets.js` rather than editing them.
- **New `.cc` in `bridge/`:** add it to `dashpilot-android/bridge/CMakeLists.txt` and the Xcode project by hand. Files under `dashpilot-ios/dashpilot/` are picked up automatically.
- **iOS CI uses Xcode 26.0:** wrap newer SDK APIs in `#if canImport(UIKit, _version: …)` as well as `#available`.
- **Developer tools and experiments** go under Settings › Developer, with the default path unchanged.

## Code style

- **Keep it short:** one-line comments, no doc comments, short README additions. Reviewers ask for this more than anything else.
- **Reuse the existing path:** no new helper, wrapper or special case when the existing mechanism works, and set or clamp each value in one place.
- **Gate the same way on both platforms**, not only ship on both (data source, firmware, gear).

## Compose pitfalls

- A `BoxWithConstraints` (any `SubcomposeLayout`) has no intrinsic size. `Modifier.height(IntrinsicSize.Min)` on a parent of one crashes at runtime.
- `clickable(enabled = false)` still consumes the press, so a parent's long press never fires. Leave the modifier off instead.

## Checking a change

A build alone doesn't count. Run the screen you changed:

- **iOS:** build the `dashpilot` scheme for the simulator and run it on a current iPhone. For layout changes, also check an iPhone Duo (folded and unfolded) and the driving dashboard.
- **Android:** `./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintVitalRelease` in `dashpilot-android`, then run it in an emulator.
- **Without a car:** set the data source to **Demo** (iOS: Settings › Developer › Data source; Android: Settings › Data source).
- **Bridge:** `cmake -B build-host -S . && cmake --build build-host && ctest --test-dir build-host` in `dashpilot-android/bridge`.
- **Car-facing changes** (decoding, commands, the connection) need a test on a car with a real DashKit. Demo hides connection and subscription bugs.

CI only builds (plus the manifest and widget checks): it runs no tests and no lint, so green CI proves little. Don't add app unit tests; iOS has no test target and Android CI doesn't run them. Decoder tests from real CAN frames go in `dashpilot-android/bridge/tests/`. In the PR's Testing section, list what you ran and on what (phone, car, firmware), and what you didn't.

For UI changes, put before and after screenshots of both apps in the PR.

## GitHub attachments

**Reading.** Reviewers post screenshots and videos in PR comments as `https://github.com/user-attachments/assets/<id>` links, and `gh pr view --comments` shows only the URL. Download each one before you answer the comment: `curl -sSL -o <dir>/shot.png <url>` into a new empty temp dir, then open the image. For a video, look at frames: `ffmpeg -i clip.mp4 -vf fps=1 <dir>/frame-%02d.png`. If you get a 404, add `-H "Authorization: token $(gh auth token)"`.

**Posting.** `gh` 2.108 and later uploads images and videos with `--attach` on `gh pr create`, `gh pr edit` and `gh pr comment` (not on issues or reviews). Never commit screenshots to the repo.

- Write the body with Markdown references to local files, `![iOS after](./ios-drive-after.png)`, and pass each file with `--attach`. `gh` uploads them and rewrites each reference to its `user-attachments` URL. A file the body doesn't reference is appended at the end.
- Only `![alt](path)` is rewritten, not `<img src="path">`. For a table of phone screenshots, which needs `width="170"`, upload first, then read the URLs back with `gh pr view --json body`, turn each into `<img src="<url>" alt="<alt>" width="170">`, and save the body with `gh pr edit --body-file`.
- Lay screenshots out in a table with one row per screen and the columns iOS before, iOS after, Android before, Android after. Above the table, say what "before" is (a commit or the PR this one is stacked on), which simulator and emulator were used, and that the data source was Demo.
- Videos render as a player.
- If some uploads fail, `gh` still saves the PR with the rest and exits non-zero. Check the exit status, then open the PR and check that every image loads.
