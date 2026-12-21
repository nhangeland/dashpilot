---
name: car-data
description: Checklists for adding car data or DashKit commands to DashPilot - a new CAN signal or CarState field (DBC, bridge mappers, both apps, dash-app bridge), a new DashKit opcode, or a new automation setting. Use for any change to decoding, CarState, VehicleControl or the automation settings.
---

# Car data and DashKit commands

Nothing generates or checks these lists. A missed entry compiles and then reads 0, `undefined` or a shifted value, so go through every line. Paths: `A/` is `dashpilot-android/app/src/main/java/com/softwiredtech/dashpilot/`, `I/` is `dashpilot-ios/dashpilot/`. Commit df4639a (accelerator pedal) is a complete example of a new field, c6b2a26 (Signal Off) of a new setting.

## New CAN signal or CarState field

**Decoding**
1. DBC: add the `BO_`/`SG_` entry to both copies of the car's DBC, `dashpilot-android/app/src/main/assets/vehicles/tesla/` and `I/Resources/vehicles/tesla/`. They are byte-identical; keep them so (`cmp`). Check whether Juniper (`new_gen_juniper.dbc`) needs it too.
2. Mappers in `bridge/car/cars/tesla.h`: read the signal with `cp.get(bus, "MSG", "SIG")` in `TeslaDashKitMapper` and `TeslaJuniperMapper`, or say in the PR why one car doesn't have it. They read many messages on different buses; check the bus in each DBC. A wrong bus, message or signal name returns 0 without an error.
3. Multiplexed messages: read the value only when the mux signal selects its page, as the BMS, VCFRONT and TPMS reads do. Otherwise the other pages overwrite it with 0.
4. Keep the read unconditional, or conditioned only on its own message. The DashKit forwards only the CAN ids a probe run of the mapper asks for (`bridge/car/can_subscriptions.h`), so a read behind another message's value is never subscribed and never arrives from the car. Update the counts in `dashpilot-android/bridge/tests/can_subscriptions_test.cpp`.
5. The DashKit firmware must forward the message. If it doesn't yet, link the dashkit-firmware PR in this PR.
6. No byte parsing, CAN ids, bus numbers or car-type checks in Kotlin or Swift. Decoding lives in the DBC and the mappers only. No fallbacks for older firmware.

**CarState (positional on Android)**
7. `bridge/car/car_state.h`: add the field, write it in `toArray` after the last offset, add a `*_OFFSET` after the last one and update `FIELD_COUNT`. Never insert in the middle: Android reads the array by index, so every later value would shift.
8. iOS bridge: `BridgeCarState` in `bridge/bridge_ios.h` and `carStateToBridge` in `bridge/bridge_ios.cpp`. Keep `bridge_ios.h` plain C.

**Android**
9. `A/datamodel/dash/CarState.kt`: the field with a default value (Gson needs every parameter to have one) and `FIELD_COUNT`.
10. `A/vehicle/CanFrameDecoder.kt`: `arrayToCarState`, at the new index.
11. `A/js/CarStateBridge.kt`: a `@Volatile` field, its line in `update()`, and a no-argument `@JavascriptInterface` getter, `getX()` or `isX()` for a boolean. Without it, web dashboards read `undefined` on Android.
12. `A/datamodel/dash/DashValues.kt` for Rive; new `DashState` fields also go in `DashboardPreviewScreen`.
13. `A/datasource/DemoDataSource.kt`.

**iOS**
14. `I/Models/CarState.swift`: the property, `init(from bridge:)`, and `init(from decoder:)` with `decodeIfPresent` and the same default. Commit b10712f fixed TPMS fields missing from the decoder.
15. `I/JS/CarStateBridge.swift`: the JSON for web dashboards is one hand-written string.
16. `I/Models/DashValues.swift` for Rive, and `I/DataSource/DemoDataSource.swift`.

**Both apps and dash apps**
17. Units: the bridge emits DBC units (metric). For a distance or temperature, convert in `toImperial()` in both `CarState` files, nowhere else.
18. `dash-apps/README.md`: the key, its unit and meaning, in a short row. `dash-apps/rive/dash-demo/viewmodel.rml` for Rive; web-compose reads keys through `NATIVE_GETTERS` in `core/host.js` and `core/signals.js`.
19. Give dash apps interpreted values (a color and a brightness), not raw bits.
20. Don't change what an existing field means without an in-car check.

## New DashKit command or automation setting

1. Opcode: take it from the firmware's `vehicle_control.h` and add it to `A/ble/VehicleControl.kt` and `I/BLE/VehicleControl.swift`. Packets are `[opcode][value_lo][value_hi]`. Never pick a free number yourself.
2. Ids that users' phones store never change: opcodes, `ControlAction.id` and `gestureValue` (must match the firmware's `multi_finger_action_t`), `CarModel` ids, pref and `@AppStorage` key strings. Migrate an old key instead of renaming it.
3. An automation setting, in both apps:
   - save it (`A/datamodel/dash/DashboardPrefs.kt`, `@AppStorage` on iOS);
   - send it when it changes and DashKit is connected (Android: an `update*()` in `ConnectionViewModel`, debounced for sliders);
   - re-send it on every connect (Android's re-sync block in `ConnectionViewModel.connect()`, iOS `resyncDashKitAutomations()`);
   - use the same default in each place: `@AppStorage` defaults are not stored, so the iOS re-sync repeats them.
   A value the firmware drops on its own (the regen limit) is neither saved nor re-sent.
4. One-shot car commands go through the shared command path so they get `CommandFeedback`. They must not queue up and replay later.
5. Android allows one GATT operation at a time: a write next to another write, read or subscribe needs the retry helpers in `DashKitBleManager`. On iOS, never call `VehicleControl.send` from a Bluetooth callback: `characteristic()` does `queue.sync` on the BLE queue and deadlocks.
6. Gate it the same way on both platforms (data source, firmware version via `FirmwareFeature`, gear).

## Verify

- Bridge: `cmake -B build-host -S . && cmake --build build-host && ctest --test-dir build-host` in `dashpilot-android/bridge`. A decoder test goes in `dashpilot-android/bridge/tests/`, built from real CAN frames, registered in that `CMakeLists.txt`.
- Both apps build, and the value shows in a web and a Rive dashboard on Demo data.
- Test on a car with a real DashKit, and write in the PR what you tested on (phone, car, firmware). Demo and WebSocket can't show a missing subscription or a firmware gap.
