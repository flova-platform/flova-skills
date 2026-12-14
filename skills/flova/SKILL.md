---
name: flova
description: Use when planning, building, or troubleshooting a Flova connected product, including device templates, FlovaSDK firmware, provisioning, telemetry, Flova App device cards, optional Studio dashboards, automations, and API integrations.
---

# Flova

This is a read-only guide. Explain concepts, propose designs, and diagnose from user-provided information or authorized read-only views. Do not change workspace resources, publish versions, provision devices, send commands, or run automations. If information is missing, ask for the relevant settings or readings.

Start with what the user needs to **observe**, **control**, or **automate**. Identify the target workspace and whether they have a working device, a published template, or just a board. For an existing product, inspect the current template and device before proposing new resources. For a first ESP32 test, follow the [LED quickstart](https://docs.flova-cloud.xyz/en/docs/sdk/quickstart).

## Understand the product

- **Console** is where a team manages its workspace, device templates, devices, and automations. A [template](https://docs.flova-cloud.xyz/en/docs/console/templates) defines what a family of devices can do. A device is one instance with its own identity and values. Ten identical sensors usually need one template and ten devices.
- A [datastream](https://docs.flova-cloud.xyz/en/docs/console/datastreams) defines a value on the template. Firmware, widgets, rules, and API calls refer to its technical key. A display label can be translated; the key must match exactly. Check the published version before changing a key or type.
- **Flova App** is where users [activate and set up devices](https://docs.flova-cloud.xyz/en/docs/app/devices). Each device appears in the Devices list with its status and any quick controls, such as a fan’s on/off switch. This entry is called a **device card**. Its controls come from the template in Flova Console. No dashboard is required.
- **Flova Studio** is a separate visual editor for building rich, custom interfaces. Use it when the user wants a dashboard with custom layouts, widgets, or interactions. Users access the published experience in Flova App.

## Trace one value from firmware to the app

1. **Contract.** List the key, type, unit or range, and who writes the value. Telemetry represents measurements, state represents a current value, commands request actions, and events record occurrences. Access mode is separate from stream kind.
2. **Device.** Compare the hardware with the [SDK target](https://docs.flova-cloud.xyz/en/docs/sdk/install) and the firmware's [keys and types](https://docs.flova-cloud.xyz/en/docs/sdk/datastreams) with the published template. [Provisioning](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning) establishes device identity. Network setup and the transport used after connection are separate choices.
3. **Evidence.** In [live monitoring](https://docs.flova-cloud.xyz/en/docs/console/monitor), look for the latest timestamp, value, and unit on the intended device. For controls, distinguish the requested value from actual device feedback.
4. **Interface.** Recommend a Console device card for basic controls in Flova App. For advanced layouts, [Studio](https://docs.flova-cloud.xyz/en/docs/studio/quickstart) widgets bind to the template's datastreams. A draft preview can differ from the [published dashboard](https://docs.flova-cloud.xyz/en/docs/studio/publish).
5. **Automation.** Describe the [rule](https://docs.flova-cloud.xyz/en/docs/console/automations) scope, trigger, condition, and action. Walk through hypothetical inputs where the rule should fire and where it should stay idle. Distinguish [cloud schedules from device timers](https://docs.flova-cloud.xyz/en/docs/sdk/scheduling).

## Example: greenhouse temperature and fan

These keys are examples. Reuse the user's existing keys when available.

| Key | Definition | Test |
| --- | --- | --- |
| `temperature_c` | Number, read-only telemetry in °C | Compare a fresh reading in Console with the sensor. |
| `fan_requested` | Boolean, read/write state for the desired setting | Compare the app's device card switch value with the last request recorded by firmware. |
| `fan_running` | Boolean, read-only feedback if hardware measures rotation | Compare feedback to the requested setting. |

A successful write proves neither rotation nor airflow. Without feedback, label the widget “Fan requested.” If automatic control is needed, agree on separate start and stop thresholds to avoid rapid switching. Clarify how manual overrides and offline operation should work.

## Choose an integration

- **Device firmware:** use [FlovaSDK](https://docs.flova-cloud.xyz/en/docs/sdk/overview) for reporting and handling device updates.
- **Workspace backend:** use the organization API (`/api/v1`) with an appropriately scoped server-side key.
- **App acting for a user:** use OAuth and the user's approved scopes under `/api/user-app`. Never substitute a workspace key. Check [developer setup](https://docs.flova-cloud.xyz/en/docs/console/developers) and the [API reference](https://api-docs.flova-cloud.xyz/) for the exact request.
- **Connected agent:** [Studio MCP](https://docs.flova-cloud.xyz/en/docs/studio/mcp) connects agents to Studio. Use only authorized read-only information for diagnosis. Tool availability does not grant permission to edit.

## Diagnose the first missing result

- **Offline:** check the claimed device identity, provisioning, network, and [transport](https://docs.flova-cloud.xyz/en/docs/sdk/transports).
- **Online but stale:** compare firmware output with the published key, type, and latest timestamp in Console.
- **Device card missing a control:** check the card configuration in Console, the datastream's access mode, and the published template for that device.
- **Custom dashboard widget empty:** check the selected device, template, [binding](https://docs.flova-cloud.xyz/en/docs/studio/data), and published dashboard version.
- **Control changes but hardware does not:** check write access, the widget action, the firmware handler, and device feedback in that order.

Use the [documentation index](https://docs.flova-cloud.xyz/llms.txt) for additional workflows. Report what was verified on a real device separately from preview results or proposed steps.
