---
name: flova-getting-started
description: Use when planning, building, or troubleshooting a Flova connected product, including device templates, FlovaSDK firmware, provisioning, telemetry, Studio dashboards, automations, and API integrations.
---

# Getting started with Flova

Start with what the user needs to **observe**, **control**, or **automate**. Identify the target workspace and whether they have a working device, a published template, or just a board. For an existing product, inspect the current template and device before proposing new resources. For a first ESP32 test, follow the [LED quickstart](https://docs.flova-cloud.xyz/en/docs/sdk/quickstart).

## Understand the product

- **Console** is where a team manages its workspace, device templates, devices, and automations. A [template](https://docs.flova-cloud.xyz/en/docs/console/templates) defines what a family of devices can do. A device is one instance with its own identity and values. Ten identical sensors usually need one template and ten devices.
- A [datastream](https://docs.flova-cloud.xyz/en/docs/console/datastreams) defines a value on the template. Firmware, widgets, rules, and API calls refer to its technical key. A display label can be translated; the key must match exactly. Check the published version before changing a key or type.
- **Studio** binds dashboard widgets to the template. The **Web App** lets a user claim and set up a device and interact with its dashboard. A dashboard designed for a template needs a specific device for live data.

## Build one working path first

1. **Define the contract.** List each value's key, type, unit or allowed range, who writes it, and how to verify it. Use telemetry for measurements, state for a current value, commands for actions, and events for occurrences. Choose read/write access separately. Save the datastreams and publish the template version.
2. **Connect one device.** Choose the [SDK target](https://docs.flova-cloud.xyz/en/docs/sdk/install) for the hardware. Match the firmware's [keys and types](https://docs.flova-cloud.xyz/en/docs/sdk/datastreams) to the published template. Implement the chosen setup flow, then [provision the device](https://docs.flova-cloud.xyz/en/docs/sdk/provisioning). Network setup and the transport used after connection are separate choices.
3. **Verify in Console.** Check [live monitoring](https://docs.flova-cloud.xyz/en/docs/console/monitor) for the intended device. Change one input and confirm a fresh value with the expected unit. For control, test a write and check what the device actually reports back.
4. **Build the interface.** In [Studio](https://docs.flova-cloud.xyz/en/docs/studio/quickstart), select the same template. Bind a display to a readable stream and a control to a writable one. Preview with a real device, then [publish](https://docs.flova-cloud.xyz/en/docs/studio/publish) and verify in the Web App. Publishing a template and publishing a dashboard are separate steps.
5. **Automate verified behavior.** Choose the [automation](https://docs.flova-cloud.xyz/en/docs/console/automations) scope, trigger, condition, and action. Test both when it should fire and when it should stay idle. For time-based work, distinguish [cloud schedules from device timers](https://docs.flova-cloud.xyz/en/docs/sdk/scheduling).

## Example: greenhouse temperature and fan

These keys are examples. Reuse the user's existing keys when available.

| Key | Definition | Test |
| --- | --- | --- |
| `temperature_c` | Number, read-only telemetry in °C | Compare a fresh reading in Console and a Studio gauge. |
| `fan_requested` | Boolean, read/write state for the desired setting | Toggle it and confirm firmware receives the change. |
| `fan_running` | Boolean, read-only feedback if hardware measures rotation | Compare feedback to the requested setting. |

A successful write proves neither rotation nor airflow. Without feedback, label the widget “Fan requested.” If automatic control is needed, agree on separate start and stop thresholds to avoid rapid switching. Clarify how manual overrides and offline operation should work.

## Choose an integration

- **Device firmware:** use [FlovaSDK](https://docs.flova-cloud.xyz/en/docs/sdk/overview) for reporting and handling device updates.
- **Workspace backend:** use the organization API (`/api/v1`) with an appropriately scoped server-side key.
- **App acting for a user:** use OAuth and the user's approved scopes under `/api/user-app`. Never substitute a workspace key. Check [developer setup](https://docs.flova-cloud.xyz/en/docs/console/developers) and the [API reference](https://api-docs.flova-cloud.xyz/) for the exact request.
- **Connected agent:** for [Studio MCP](https://docs.flova-cloud.xyz/en/docs/studio/mcp), check available tools and access before editing. If access is unavailable, give the user the equivalent Studio steps.

## Diagnose the first missing result

- **Offline:** check the claimed device identity, provisioning, network, and [transport](https://docs.flova-cloud.xyz/en/docs/sdk/transports).
- **Online but stale:** compare firmware output with the published key, type, and latest timestamp in Console.
- **Console correct but widget empty:** check the selected device, template, [binding](https://docs.flova-cloud.xyz/en/docs/studio/data), and published dashboard version.
- **Control changes but hardware does not:** check write access, the widget action, the firmware handler, and device feedback in that order.

Use the [documentation index](https://docs.flova-cloud.xyz/llms.txt) for additional workflows. Report what was verified on a real device separately from preview results or proposed steps.
