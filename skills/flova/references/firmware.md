# Firmware and FlovaSDK

Firmware is the program running on the physical device. Console can describe a temperature stream, but only the device software can read the sensor and report it. A new board needs compatible firmware before it can participate in the product. A finished device usually already has it.

For a new board, the development path is: published template → firmware matching the board and stream keys → build for the target → upload to the board → activation and setup → observed readings and feedback. [Flova IDE](https://docs.flova-cloud.xyz/en/docs/sdk/ide) and local toolchains provide build and upload workflows. [Flova MCP](mcp.md) can supply template and SDK context for a firmware review; that is different from flashing a board.

## Pick a starting point

- First ESP32 connection: the [LED quickstart](https://docs.flova-cloud.xyz/en/docs/sdk/quickstart) covers the complete example. Its dashboard illustrates one interface, not a requirement for every product.
- Sensor plus control: the [first sketch](https://docs.flova-cloud.xyz/en/docs/sdk/first-sketch) uses simulated temperature and an LED. This separates connectivity problems from sensor wiring or calibration.
- Existing project: identify the board, SDK version, build environment and published keys. Check the [target guide](https://docs.flova-cloud.xyz/en/docs/sdk/install) before using Arduino examples for ESP8266, Linux, or portable C++.

## ESP32 Bluetooth onboarding

For automatic enrollment, choose a published Bluetooth template and create a device for its activation QR. Flash the Bluetooth LED example with the same firmware for every unit. Keep calling `device.run()`. The indicator defaults to GPIO 2 and can be changed with `device.begin(pin)`. Use a plain active-high LED.

In Flova App on Android, scan the activation QR, name the device and center its blinking light in the camera. Select Wi-Fi after the app finds the matching board. Do not request an organization key, pairing code or serial credential installation. A previously enrolled unit retains its identity. Check [Bluetooth onboarding](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning) for recovery guidance.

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

## Connection and lifecycle

Activation links a unit to an account. Provisioning gives the device its identity and setup information. The transport carries subsequent traffic. Knowing that setup succeeded does not establish that telemetry is arriving. For a Wi-Fi change, consult the identity-preserving recovery options before considering a reset. Avoid asking for device credentials or activation codes.

Official guides: [Datastream behavior](https://docs.flova-cloud.xyz/en/docs/sdk/datastreams) · [Timers](https://docs.flova-cloud.xyz/en/docs/sdk/timers) · [Provisioning](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning) · [Transport](https://docs.flova-cloud.xyz/en/docs/sdk/transports) · [SDK reference](https://docs.flova-cloud.xyz/en/docs/sdk/reference)
