# Flova MCP: workspace context for agents

Flova MCP connects an agent to the user's authorized Flova workspace. It spans the platform. A dashboard is not required. The skill explains how Flova works; MCP can provide evidence about a particular workspace. Without a connection, answer from the guides and clearly identify what remains unverified.

## Connection and scope

The hosted endpoint is `https://mcp.flova.ir/mcp`. Authentication uses Flova OAuth in the user's browser, where they choose a workspace and review access. The [client setup examples](https://docs.flova-cloud.xyz/en/docs/studio/mcp) appear in the Studio documentation but describe the shared server.

Check the client's available tools and resources. `flova://workspace/context` identifies the active organization, role and scopes. A missing tool can reflect permissions. A result from the wrong workspace is not evidence that a device is missing. This guide uses authorized read-only capabilities, even when the server also offers editing tools.

## Match the question to the evidence

| User question | Useful MCP context |
| --- | --- |
| Why does this product lack a switch? | Console template versions, datastreams, access modes and `flova://console/authoring` |
| Which units went offline yesterday? | Device search, timelines, alarms and connection events for the requested window; current status alone is insufficient |
| Does my sketch match my product? | Published keys and types, firmware context and `flova://firmware/sdk` alongside the user's sketch |
| Which devices received an update? | OTA releases, compatible targets, rollout summaries and per-device evidence where available |
| Why didn't I get an alert? | Workspace or device rule scope, active version, trigger inputs and run history |
| What was the hourly average temperature? | FlovaQL catalog, `flova://flovaql/authoring`, metric, device filter, period and aggregation |
| Why does the custom screen show the wrong room? | Studio dashboard context, widget source, binding and `flova://studio/dashboard-authoring` |

## Example: “My ESP32 reports humidity but the app is blank”

1. Identify the workspace and unit. If several match the name, ask which one rather than guessing.
2. Compare the published template key and type with the firmware declaration. A serial log proves a local reading, not cloud delivery.
3. Look for the unit's reported value and time. If absent, focus on firmware and connection evidence. If recent, check what the app is meant to display.
4. For the standard experience, check the card configuration in Console. Only inspect Studio bindings if the user is viewing a custom dashboard.

Firmware context and OTA visibility do not imply direct hardware access. Flova MCP does not flash boards, provision devices, issue activation codes, publish OTA releases, or send direct device commands.
