# Firmware and FlovaSDK

Firmware is the program running on the physical device. Console can describe a temperature stream, but only the device software can read the sensor and report it. A new board needs compatible firmware before it can participate in the product. A finished device usually already has it.

For a new board, the development path is: published template → firmware matching the board and stream keys → build for the target → upload to the board → activation and setup → observed readings and feedback. [Flova IDE](https://docs.flova-cloud.xyz/en/docs/sdk/ide) and local toolchains provide build and upload workflows. [Flova MCP](mcp.md) can supply template and SDK context for a firmware review; that is different from flashing a board.

## Pick a starting point

- First ESP32 connection: the [LED quickstart](https://docs.flova-cloud.xyz/en/docs/sdk/quickstart) covers the complete example. Its dashboard illustrates one interface, not a requirement for every product.
- Sensor plus control: the [first sketch](https://docs.flova-cloud.xyz/en/docs/sdk/first-sketch) uses simulated temperature and an LED. This separates connectivity problems from sensor wiring or calibration.
- Existing project: identify the board, SDK version, build environment and published keys. Check the [target guide](https://docs.flova-cloud.xyz/en/docs/sdk/install) before using Arduino examples for ESP8266, Linux, or portable C++.

## Choose setup, control and updates separately

Inspect `platformio.ini`, the sketch and the SDK selected by the include paths. An exported project may build against `.flova-sdk` rather than a sibling SDK checkout. Check `packages/flova-arduino/include/FlovaFeatures.h` before applying these instructions to an older release.

All four switches below default to `0` in the feature-gated SDK. Set only the requested ones to `1` before any Flova include. For multiple source files, use consistent PlatformIO `build_flags` such as `-DFLOVA_ENABLE_SOFTAP=1`. Preserve inherited flags.

| Need | Build switch | Board and behavior |
| --- | --- | --- |
| Send Wi-Fi credentials from a phone over Bluetooth | `FLOVA_ENABLE_BLE_PROVISIONING` | `FlovaEsp32Ble` accepts enrollment over BLE, then joins Wi-Fi. |
| Control a paired device nearby | `FLOVA_ENABLE_BLE_CONTROL` | `FlovaEsp32Ble` uses the enrolled identity and allowed controls. This alone cannot pair a new unit. |
| Join the board's Wi-Fi hotspot for setup or recovery | `FLOVA_ENABLE_SOFTAP` | `FlovaEsp32` or `FlovaEsp8266`. Check the setup password and the matching Wi-Fi recovery example. |
| Install firmware remotely | `FLOVA_ENABLE_OTA` | Check firmware target, boot layout and available space. `enableOta(true)` cannot restore an installer omitted at build time. |

**When someone asks for Bluetooth and Wi-Fi together**, distinguish these cases:

- **Bluetooth setup of Wi-Fi:** use BLE provisioning alone. The phone stays off the board's hotspot.
- **Bluetooth control while online:** use the `esp32-local-control` environment as the reference. Keep its NimBLE-Arduino dependency, `FLOVA_NIMBLE_CONTROL` and matching profile flags. The non-NimBLE control path waits for the cloud link to disconnect. Enable BLE provisioning too if this firmware must enroll fresh units.
- **Two setup options on one ESP32:** check for `FlovaEsp32DualProvisioning.h`. Use `FlovaEsp32Ble` with both `FLOVA_ENABLE_BLE_PROVISIONING=1` and `FLOVA_ENABLE_SOFTAP=1`. The `esp32-dual-setup` example also opts into nearby control. A fresh unit offers BLE and a setup hotspot concurrently. The first accepted handoff closes both, before cloud activation finishes. A saved BLE owner prevents an alternate hotspot claim. `FlovaEsp32` alone does not start BLE.

For dual setup, choose `FLOVA_SETUP_PASSWORD` (8–63 characters) if the hotspot should require a password; the SDK default is open. A hotspot claim saves Wi-Fi credentials but does not enroll a Bluetooth control key. Keep the dual profile on subsequent builds so the board can reload either credential store. Test each route on a separate fresh unit, then reboot and verify the winning credentials reconnect without reopening setup.

With both setup methods off, use a board with saved credentials. Preserve the identity and storage path when changing builds. Don't erase flash to troubleshoot a control-only build: it cannot recreate the pairing.

## ESP32 Bluetooth onboarding

For first-time setup **and** nearby control, start with the `esp32-local-control` profile and the following sketch declarations. Omit the second define for setup alone.

```cpp
#define FLOVA_ENABLE_BLE_PROVISIONING 1
#define FLOVA_ENABLE_BLE_CONTROL 1
#include <FlovaEsp32Ble.h>

FlovaEsp32Ble device;
auto led = FLOVA_DATASTREAM(device, bool, "LED");
```

Match `LED` exactly to the published writable Boolean key. Set the output to a safe initial state and register `FLOVA_ON_WRITE(led, setLed)` before `device.begin()`. Check its return value. In `loop()`, call `device.run()` frequently. For initial feedback, report the pin state only when `device.runtimeReady() && !FLOVA_HAS_VALUE(led)` so startup doesn't overwrite an existing value. Account for active-low LEDs.

For automatic enrollment, choose a published Bluetooth template and create a device for its activation QR. Flash the Bluetooth LED example with the same firmware for every unit. Keep calling `device.run()`. `device.begin()` needs no indicator or button. Use `device.begin(ledPin, allowSetup)` for an optional indicator and custom first-claim policy.

In Flova App on Android, activate and name the device, select the nearby device, choose Wi-Fi and tap Connect. Do not request an organization key, pairing code or serial credential installation. A previously enrolled unit retains its identity. Check [Bluetooth onboarding](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning) for recovery guidance.

## Follow a reading in one direction

Suppose the template defines `room_c` as a numeric temperature. These Arduino fragments illustrate the data path inside an existing sketch; they omit initialization and error handling.

```cpp
auto room = FLOVA_DATASTREAM(device, float, "room_c");
```

The firmware associates a typed handle with the exact key. A sample such as `FLOVA_REPORT(room, 23.4f)` represents an observation. It does not call a remote-write handler. A local `FLOVA_READ(room)` uses cached state; it does not ask the cloud for a fresh reading.

When reviewing a sketch, check that streams are resolved before `begin()`, the device loop runs regularly, and periodic sampling doesn't block connection handling. Compare a sample's unit and timestamp with the device's reported value in Console.

## Follow a request in the opposite direction

For a writable Boolean such as `fan_requested`, `FLOVA_ON_WRITE` associates the stream with the handler for incoming writes. `FLOVA_WRITE` represents a local application command. Neither is a substitute for reporting observed state.

Trace the request through the handler, the device's accepted state, and any independent feedback. A controller can accept “on” while a disconnected fan remains stationary. If the product has no rotation sensor, describe the value as requested or commanded, not measured rotation.

## Build and verify the selected features

1. Run `pio run -e <environment>` in the project. Compare flash bytes with the **application partition**, not total chip capacity. Disabling OTA does not resize an A/B layout. PlatformIO RAM usage is static allocation; measure free heap separately during Wi-Fi, TLS and BLE activity.
2. For size regressions, compare builds of the same sketch and partition layout. Check the linker map for Bluedroid provisioning and NimBLE control. In one ESP32 LED build with a 1,966,080-byte app slot, neither BLE feature used 50.0%, control alone 63.7%, provisioning alone 90.7%, and both 95.1%. These are measurements, not limits or predictions for other boards.
3. When uploading, verify the board and port, then use `pio run -e <environment> -t upload --upload-port <port>`. Report build, upload and hardware checks separately. Verify first setup on a fresh test unit and reconnection after reboot on an enrolled one.
4. For nearby control, check the published control permissions, pairing, runtime readiness and applied configuration. Test a physical change with the phone offline while the board stays online, then verify cloud control separately. A successful Wi-Fi connection alone proves neither path.

## Connection and lifecycle

Activation links a unit to an account. Provisioning gives the device its identity and setup information. The transport carries subsequent traffic. Knowing that setup succeeded does not establish that telemetry is arriving. For a Wi-Fi change, consult the identity-preserving recovery options before considering a reset. Avoid asking for device credentials or activation codes.

Official guides: [Datastream behavior](https://docs.flova-cloud.xyz/en/docs/sdk/datastreams) · [Timers](https://docs.flova-cloud.xyz/en/docs/sdk/timers) · [Provisioning](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning) · [Transport](https://docs.flova-cloud.xyz/en/docs/sdk/transports) · [SDK reference](https://docs.flova-cloud.xyz/en/docs/sdk/reference)
