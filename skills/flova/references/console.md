# From a product idea to a fleet

## “I have 20 rooms. Do I need 20 templates?”

Usually one template and 20 devices. A **workspace** is the team's area in Console. A **template** (also called a Device Type) describes what all units of a product understand. A **device** represents one physical unit with its own identity, connection, and readings. Room names distinguish instances. Different names or readings alone don't justify different templates.

For a new design, ask what each unit measures, what a person can change, and what the hardware can confirm. For an existing design, start with its published version and reuse its keys.

## Example: a room thermostat

| Everyday requirement | Example technical key | Design |
| --- | --- | --- |
| Show room temperature | `room_c` | Numeric, read-only telemetry in °C |
| Remember the requested temperature | `target_c` | Numeric, read/write state with limits supported by the device |
| Show whether heating is active | `heating_active` | Boolean, read-only state based on device feedback |
| Record a sensor fault | `sensor_fault` | Event for an occurrence; use a separate state if users need to know whether the fault persists |

The target and the reading can both be correct while they differ. A one-time action, unlike a persistent setting, belongs in a command. Choose the value type, direction of access, and stream kind independently.

The display name can be translated. The technical key must start with an English letter, contain only English letters, digits and underscores, and be at most 64 characters. A renamed key affects firmware, cards, rules, queries, and custom interfaces that reference it.

## What depends on what?

1. A template defines the setup method, datastreams and card controls. For a basic switch, look for writable Boolean state and the corresponding control in the template's card settings.
2. A draft is editable. **Ready to publish** means validation passed, not that devices use it. Device creation requires a published version.
3. Each device needs its own identity. Batch creation suits many similar units. Activation material is per unit; a shared template does not mean a shared activation code.
4. The app shows the user's activated units. Firmware must understand the published keys. A custom Studio experience has its own publication state.

## Three independent versions

A template describes capabilities. Firmware implements them. A Studio dashboard, if present, presents them. Restoring a template does not reinstall older firmware or erase stored readings. For a fleet discrepancy, compare these versions on one working and one affected unit before recommending changes. For OTA, a **release** is a firmware package; a **rollout** targets compatible units. A release listed in Console is not proof of installation.

Official guides: [Templates](https://docs.flova-cloud.xyz/en/docs/console/templates) · [Datastream fields](https://docs.flova-cloud.xyz/en/docs/console/datastreams) · [Devices and batches](https://docs.flova-cloud.xyz/en/docs/console/devices) · [OTA](https://docs.flova-cloud.xyz/en/docs/console/ota)
