# Rules, schedules, and alerts

## Translate “tell me when…” into a rule

Ask which units are involved, what should start the check, what must be true, and what outcome the user wants. A **trigger** starts evaluation. A **condition** filters it. An **action** is the intended result. A notification, a change to a device value, and a call to another service are different outcomes.

| Need | Appropriate starting point |
| --- | --- |
| Same behavior for every unit of one product | Device automation on the Device Type; follows the published version |
| One named sensor affects another named unit | Workspace automation with explicit device sources and targets |
| A particular unit goes offline or logs an event code | Workspace device status or device event trigger |
| External service supplies the event | Workspace webhook trigger; distinguish it from an outgoing webhook action |
| Every morning at a specific time | Cloud schedule; clarify time zone and expected offline behavior |
| Sample locally every few seconds | Firmware timer; an interval is different from a calendar schedule |

## Example: “Warn me when the fridge gets too warm”

Suppose the user means **above 8 °C**, once per incident. A temperature update with a condition `temperature_c > 8` identifies high readings. It does not by itself express “once per incident.” Discuss the difference using sample data:

| Samples in order | Expected outcome |
| --- | --- |
| 7, 8 | No warning; equality is not above 8 |
| 9 | Start of a high-temperature episode |
| 10, 9 | Still the same episode |
| 7, 9 | Recovery, then a new episode |

Ask what counts as recovery and whether brief spikes count. Check the documented trigger and state options before promising suppression or a duration condition. No incoming samples is a different problem from a normal reading.

## “Nothing notified me”

First distinguish a saved draft from the active rule. Workspace rules have a deployment state; device rules follow a template version. Then compare trigger source, device, event code or key, units, and condition with a known event. If the alert appears in **Flova App → Alerts**, investigate browser notification permission and device support rather than the trigger. If it is missing there too, start with rule evaluation and the intended recipient.

Official guides: [Automation nodes and scopes](https://docs.flova-cloud.xyz/en/docs/console/automations) · [Event warnings](https://docs.flova-cloud.xyz/en/docs/sdk/event-alerts) · [Schedules vs timers](https://docs.flova-cloud.xyz/en/docs/sdk/scheduling) · [Notifications](https://docs.flova-cloud.xyz/en/docs/app/alerts)
