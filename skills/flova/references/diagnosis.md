# Find the first missing result

Ask for one affected device, one value, the expected result, and the approximate time with time zone. A single example is easier to trace than a whole fleet. Use redacted screenshots or readings, never credentials.

## Which screen answers the question?

| Question | Evidence |
| --- | --- |
| Does this user see the right unit? | Flova App → Devices, account and device name |
| Did this unit connect? | Console → Devices → device status and last connection |
| What did it actually report? | Device → Datastreams → reported value and last change |
| What was it asked to do? | Same row → desired value and sync state |
| What happened across devices? | Template → Live monitor → device, channel, range and events |
| Is this a display issue? | Compare the value above with the device card or the published Studio binding |

## “It’s online but the temperature is blank”

Online means recent presence. It does not prove that every stream has reported. If the reported value is absent, compare the firmware key, type, sampling path and published template. If other streams are fresh, concentrate on this one. If all are stale, inspect the connection timeline and firmware loop. If Console is fresh but the app is blank, investigate the selected unit and interface instead of reconnecting the board.

## “The switch says on, but nothing happened”

For a read/write state, compare desired and reported values **for the same key**. These examples are clues, not proof of a particular failure:

| Desired | Reported | Next question |
| --- | --- | --- |
| On | Off, older timestamp | Was the device connected after the request? What does sync state show? |
| On | Off, newer timestamp | Did firmware reject or override the request? Is a rule involved? |
| On | On | Does this represent accepted state or physical feedback? |
| Unchanged | Unchanged | Is this control bound to the right unit and writable key? |

## “The chart is empty”

A latest value is not a history series. Live monitor's live range is the last 15 minutes. Compare the device, time window, stored readings and any saved query before checking the chart. If only one view is stale, check its live connection and whether the user is looking at a draft or published version.

End with the last confirmed fact and the smallest next check. Example: “Console received 22 °C at 10:14. The board is reporting. Which device is selected in the chart?”

Official guides: [Monitoring](https://docs.flova-cloud.xyz/en/docs/console/monitor) · [App issues](https://docs.flova-cloud.xyz/en/docs/app/troubleshooting) · [Studio issues](https://docs.flova-cloud.xyz/en/docs/studio/support)
