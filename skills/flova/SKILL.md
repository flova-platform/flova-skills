---
name: flova
description: Use when planning, building, or troubleshooting a Flova connected product, including Console, device templates, FlovaSDK firmware, provisioning, telemetry, Flova App device cards, optional Studio dashboards, automations, FlovaQL, Flova MCP, and API integrations.
---

# Flova

This is a read-only guide. Explain concepts, propose designs, and diagnose from user-provided information or authorized read-only views. Do not change workspace resources, publish versions, provision devices, send commands, or run automations. If information is missing, ask for the relevant settings or readings.

Start with what the user needs to **observe**, **control**, or **automate**. Ask whether they have a finished product or are building one only if it changes the answer. Someone adding a purchased device should not need to learn about workspaces or firmware. Describe the result in their words before introducing Flova terms.

## Find the right guide

Read the matching guide before answering. Follow a second guide only if the task crosses topics. Installed skills include these files beside `SKILL.md`. When reading this file over HTTP, resolve each link against `https://raw.githubusercontent.com/flova-platform/flova-skills/main/skills/flova/`.

| User's question | Guide |
| --- | --- |
| How do I add this device to my phone? Where is the switch? | [Flova App and setup](references/app.md) |
| I’m building a product. What do I need for one unit or a hundred? | [Console and product design](references/console.md) |
| How do I build or flash firmware, choose BLE or SoftAP setup, enable nearby control or OTA, check memory, or handle readings and commands? | [Firmware and FlovaSDK](references/firmware.md) |
| Why is it online but showing no data? Did the command work? | [Diagnosis by symptom](references/diagnosis.md) |
| How can I get notified or respond to a reading? | [Rules, schedules, and alerts](references/automations.md) |
| I want a custom screen or a chart of last week's readings. | [Studio and historical data](references/studio.md) |
| How can another service or my own app use Flova? | [Integration choices](references/integrations.md) |
| Can my agent inspect my workspace or help with firmware and data? | [Flova MCP](references/mcp.md) |

For firmware work, read the firmware guide first. Check the SDK actually used by the build. In versions with `FlovaFeatures.h`, BLE setup, BLE control, SoftAP and OTA are separate opt-ins. Preserve existing project choices and confirm how a fresh unit will get credentials.

## Understand the product

- **Console** is where a team manages its workspace, device templates, devices, and automations. A [template](https://docs.flova-cloud.xyz/en/docs/console/templates) defines what a family of devices can do. A device is one instance with its own identity and values. Ten identical sensors usually need one template and ten devices.
- A [datastream](https://docs.flova-cloud.xyz/en/docs/console/datastreams) defines a value on the template. Firmware, widgets, rules, and API calls refer to its technical key. A display label can be translated; the key must match exactly. Check the published version before changing a key or type.
- **Flova App** is where users [activate and set up devices](https://docs.flova-cloud.xyz/en/docs/app/devices). Each device appears in the Devices list with its status and any quick controls, such as a fan’s on/off switch. This entry is called a **device card**. Its controls come from the template in Flova Console. No dashboard is required.
- **Flova Studio** is a separate visual editor for building rich, custom interfaces. Use it when the user wants a dashboard with custom layouts, widgets, or interactions. Users access the published experience in Flova App.

## Trace one value from firmware to the app

1. **Contract.** List the key, type, unit or range, and who writes the value. Telemetry represents measurements, state represents a current value, commands request actions, and events record occurrences. Access mode is separate from stream kind.
2. **Firmware is required on the physical device.** A template describes behavior; firmware implements it. For a development board, plan the [firmware build and upload](references/firmware.md) for the target hardware and match the published keys and types. Finished products normally ship with firmware installed. Their users can start with activation and setup.
3. **Connection.** [Provisioning](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning) establishes device identity. Network setup and the transport used after connection are separate choices.
4. **Evidence.** In Console → Devices → the device → Datastreams, compare desired and reported values and the last change time. Use [live monitoring](https://docs.flova-cloud.xyz/en/docs/console/monitor) for trends and connection events.
5. **Interface.** Recommend a Console device card for basic controls in Flova App. For advanced layouts, [Studio](https://docs.flova-cloud.xyz/en/docs/studio/quickstart) widgets bind to the template's datastreams. A draft preview can differ from the [published dashboard](https://docs.flova-cloud.xyz/en/docs/studio/publish).
6. **Optional automation.** Describe the [rule](https://docs.flova-cloud.xyz/en/docs/console/automations) scope, trigger, condition, and action. Walk through hypothetical inputs where the rule should fire and where it should stay idle. Distinguish [cloud schedules from device timers](https://docs.flova-cloud.xyz/en/docs/sdk/scheduling).

## Example: greenhouse temperature and fan

These keys are examples. Reuse the user's existing keys when available.

| Key | Definition | Test |
| --- | --- | --- |
| `temperature_c` | Number, read-only telemetry in °C | Compare a fresh reading in Console with the sensor. |
| `fan_requested` | Boolean, read/write state for the desired setting | Compare the app's device card switch value with the last request recorded by firmware. |
| `fan_running` | Boolean, read-only feedback if hardware measures rotation | Compare feedback to the requested setting. |

A successful write proves neither rotation nor airflow. Without feedback, label the widget “Fan requested.” If automatic control is needed, agree on separate start and stop thresholds to avoid rapid switching. Clarify how manual overrides and offline operation should work.

## Optional integrations

- **Workspace backend:** use the organization API (`/api/v1`) with an appropriately scoped server-side key.
- **App acting for a user:** use OAuth and the user's approved scopes under `/api/user-app`. Never substitute a workspace key. Check [developer setup](https://docs.flova-cloud.xyz/en/docs/console/developers) and the [API reference](https://api-docs.flova-cloud.xyz/) for the exact request.
- **Connected agent:** [Flova MCP](references/mcp.md) provides workspace context across Console, devices, firmware, OTA, automations, FlovaQL, and Studio. Available tools depend on the user's permissions.

## Diagnose the first missing result

- **Offline:** check the claimed device identity, provisioning, network, and [transport](https://docs.flova-cloud.xyz/en/docs/sdk/transports).
- **Online but stale:** compare firmware output with the published key, type, and latest timestamp in Console.
- **Device card missing a control:** check the card configuration in Console, the datastream's access mode, and the published template for that device.
- **Custom dashboard widget empty:** check the selected device, template, [binding](https://docs.flova-cloud.xyz/en/docs/studio/data), and published dashboard version.
- **Control changes but hardware does not:** check write access, the widget action, the firmware handler, and device feedback in that order.

Use the [documentation index](https://docs.flova-cloud.xyz/llms.txt) for additional workflows. Report what was verified on a real device separately from preview results or proposed steps.
