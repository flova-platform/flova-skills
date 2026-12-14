# Choose an integration by who is acting

Start with “Whose devices should this application see?” The programming language alone does not decide the integration.

| Request | Principal and interface |
| --- | --- |
| Our internal service reads our fleet | Workspace service with a scoped API key under `/api/v1` |
| Customers connect their own Flova accounts to my app | Each user's OAuth authorization under `/api/user-app` |
| Our service needs a message when a condition occurs | Consider an [outgoing webhook](automations.md) instead of periodic polling |
| An assistant needs live workspace context | [Flova MCP](mcp.md) for devices, templates, firmware, automation, telemetry, and dashboards |

## Example: a daily temperature summary

For an organization's own fleet, identify the set of devices, the temperature key, the reporting time zone and the desired aggregation. The last known reading cannot answer “What was yesterday's maximum?” Use stored telemetry or a suitable FlovaQL result. Include units and distinguish a missing interval from a true zero.

For a consumer app showing each customer their own summary, the calculation might be identical, but the access model changes. The user's grant and accessible devices determine the data available. A broad workspace key is not a fallback for a missing user grant.

## Review an integration proposal

- Match the API family, method, path, credential type, required scope and response shape against the [API reference](https://api-docs.flova-cloud.xyz/). Do not derive endpoints from Console page URLs.
- For workspace access, distinguish listing devices (`devices:read`), current stream values (`datastreams:read`), history (`telemetry:read`) and queries (`flovaql:read`). Check the exact operation before suggesting permissions. These examples are not an OAuth scope list.
- Workspace secrets belong on a backend, never in a browser bundle, firmware example or screenshot. For troubleshooting, ask for a redacted error, route family and intended resource, not a key or token.
- For unexpected empty results, compare the account, workspace or user grant, device identity, time window and pagination before assuming no data exists.

Official guides: [API keys and developer apps](https://docs.flova-cloud.xyz/en/docs/console/developers) · [Workspace access](https://docs.flova-cloud.xyz/en/docs/console/workspace)
