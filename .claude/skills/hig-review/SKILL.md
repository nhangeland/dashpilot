---
name: hig-review
description: Audit DashPilot screens against Apple's Human Interface Guidelines (and the matching Android rules), fix what fails in both apps, and verify in the simulator and emulator. Use when asked for a HIG, design, accessibility or UX review, or before merging a large UI change.
---

# HIG review

Review the screens in scope (the whole app, or what the current diff touches) against the checklist below. The rules in [AGENTS.md](../../../AGENTS.md) are the short version; this is the full pass.

## 1. Find the screens

- iOS: `dashpilot-ios/dashpilot/UI/` and the views in `Models/VehicleControls.swift`.
- Android: `dashpilot-android/app/src/main/java/com/softwiredtech/dashpilot/ui/`.
- Dashboards: `dash-apps/`. They draw under the system bars, so check them for safe areas as well.

List each screen with its iOS and Android file before you start, so nothing gets reviewed in one app only.

## 2. Checklist

Check every item for each screen. Write down what fails, with `file:line`.

**Layout and safe areas**
- Nothing interactive or essential sits under the Dynamic Island, notch, home indicator or camera cutout, in portrait and in landscape.
- iPhone Duo, folded and unfolded: there is no top inset, and the status bar is a strip on the trailing side. Corner-anchored controls collide with content there.
- The driving dashboard has a visible way out (the back button), and nothing on it moves with the data. For example, units don't shift as the speed's digit count changes.
- Content fits at the largest Dynamic Type size without clipping. Scroll rather than truncate.

**Text and color**
- Fixed sizes use `.dashFont` (iOS) or `sp` (Android).
- Contrast is at least 4.5:1 for text under 18 pt and 3:1 for large text and icons. Compute it; don't eyeball it. On the accent green, use `dashOnAccent` / `OnAccentColor`.
- Nothing depends on color alone: the state is also in text, an icon or the shape.
- The app is always dark: no light-mode surfaces, white flashes, or light status bar.

**Controls**
- Targets are at least 44 pt / 48 dp, including icon buttons and row trailing controls.
- Toggles with an unknown real state become explicit actions (Open/Close, On/Off).
- Destructive or car-opening actions (doors, frunk, firmware update) ask first and say what will happen.
- Controls that can't work right now (in gear, old firmware, disconnected) are disabled and say why. Don't hide them.
- Every command gives feedback: a haptic, and a visible error when it wasn't sent or DashKit refused it.
- Gestures have a visible alternative. A long press (like Pin to Drive) is also reachable from a menu or the accessibility actions.

**Accessibility**
- VoiceOver / TalkBack: icon-only controls have labels, values read sensibly (units, not "km slash h"), selected states are exposed, headers are marked, and rows read as one element.
- The reading order follows the visual order.
- Custom controls declare their trait or role (button, tab bar, adjustable).

**Navigation and system behavior**
- iOS: the system tab bar in portrait and on foldables, the custom rail in landscape. Tapping the selected tab returns to the root.
- Screens have system titles and back buttons.
- Permission prompts (Bluetooth) come after an explanation, at the moment they are needed. Denied or off states offer Open Settings.
- Strings are localized in `Localizable.xcstrings` and `strings.xml`. List the missing de/hu translations.

## 3. Fix

Fix both apps in the same change, and keep fixes minimal and in the existing style. If a rule conflicts with a deliberate product choice (for example the landscape rail instead of the tab bar), keep the choice and list it under "Decisions to review" in the PR instead of changing it.

## 4. Verify

Run the app; reading the code isn't enough.

1. Build:
   - iOS: the `dashpilot` scheme for the simulator, `CODE_SIGNING_ALLOWED=NO` is fine.
   - Android: `./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintVitalRelease`.
2. Set the data source to **Demo**:
   - iOS: Settings › Developer › Data source. It resets when the app relaunches.
   - Android: Settings › Data source.
3. Visit every screen you changed. At minimum, check:
   - Drive, Commands, Automations, Settings, Settings › DashKit, Battery and Climate.
   - The driving dashboard in both orientations.
4. Devices:
   - A current iPhone simulator.
   - An iPhone Duo simulator, folded and unfolded, including the dashboard.
   - An Android emulator with a camera cutout.
5. Turn on the largest text size and VoiceOver or TalkBack for at least the screens you changed.
6. Take before and after screenshots of each changed screen on both platforms. Use the same data and state in both, so only the change differs. Put them in the PR as a table, hosted on the `pr-assets` branch (see "GitHub attachments" in [AGENTS.md](../../../AGENTS.md)).

## 5. Report

List, per screen:
- What failed and how it was fixed, with links to the files.
- What was left as a decision.
- What wasn't verified and why (for example, "landscape on a regular iPhone: no rotation in the simulator tools").
