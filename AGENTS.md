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

## Compose pitfalls

- A `BoxWithConstraints` (any `SubcomposeLayout`) has no intrinsic size. `Modifier.height(IntrinsicSize.Min)` on a parent of one crashes at runtime.
- `clickable(enabled = false)` still consumes the press, so a parent's long press never fires. Leave the modifier off instead.

## Checking a change

A build alone doesn't count. Run the screen you changed:

- **iOS:** build the `dashpilot` scheme for the simulator and run it on a current iPhone. For layout changes, also check an iPhone Duo (folded and unfolded) and the driving dashboard.
- **Android:** `./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintVitalRelease` in `dashpilot-android`, then run it in an emulator.
- **Without a car:** set the data source to **Demo** (iOS: Settings › Developer › Data source; Android: Settings › Data source).

For UI changes, put before and after screenshots of both apps in the PR.
