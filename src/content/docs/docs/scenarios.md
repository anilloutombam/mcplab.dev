---
title: Scenarios
description: Define deterministic fault calls and expectations in JSON.
---

A scenario describes one primary tool call, its deadline, and the expected observation.
Scenario JSON files are limited to 1 MiB (1,048,576 bytes).

```json
{
	"name": "bounded delay succeeds",
	"call": { "tool": "delay", "args": { "delayMs": 250 } },
	"timeoutMs": 1000,
	"expect": {
		"outcome": "success",
		"maxDurationMs": 500,
		"result": { "isError": false, "textContains": "\"status\":\"delayed\"" }
	}
}
```

`outcome` is `success`, `error`, or `timeout`. `textContains` is case-sensitive and searches only MCP content items whose type is `text`. If `timeoutMs` is omitted, the CLI applies a 30-second deadline.

## Editor validation

Copy the [versioned schemas](https://github.com/anilloutombam/mcp-failure-lab/tree/main/schemas/v1)
from the Failure Lab source checkout into your project. Use `scenario.schema.json` for any
scenario, including calls to external tools and cases that intentionally pass invalid arguments.
Use `fault-scenario.schema.json` to check argument names, types, and ranges for bundled tools in
both primary and observer calls. Tool availability depends on the runner and transport.

For VS Code, put the schemas under `schemas/v1/` in your workspace and add the following to
`.vscode/settings.json`. Adjust the file patterns to match your filenames.

```json
{
	"json.schemas": [
		{ "fileMatch": ["**/*.scenario.json"], "url": "./schemas/v1/scenario.schema.json" },
		{ "fileMatch": ["**/*.fault-scenario.json"], "url": "./schemas/v1/fault-scenario.schema.json" },
		{ "fileMatch": ["**/*.target.json"], "url": "./schemas/v1/target.schema.json" }
	]
}
```

Keep the schema associations in the editor settings. Failure Lab rejects extra top-level fields
such as `$schema` in scenario and target files. See [External MCP targets](/docs/external-targets/#editor-validation)
for what the target schema checks.

## Protocol liveness calls

`protocol_ping_liveness` sends a protocol ping during its own primary tool call. Its arguments
configure activation and a separate liveness deadline; the scenario's `timeoutMs` still bounds
the whole client call. Allow enough time for `pingAfterMs`, `livenessTimeoutMs`, and any
`completionDelayMs`, plus transport overhead.

Set the optional top-level `protocolVersion` to `"2025-11-25"` or `"2026-07-28"` for built-in
execution. Omitting it keeps the modern `2026-07-28` default. Legacy execution uses linked
in-memory MCP transports; modern execution uses the in-process HTTP handler. Protocol selection
applies to both the primary and observer calls. It is rejected with `--target`, where the external
client negotiates its own protocol.

The included `protocol-ping-liveness.json` selects `"2025-11-25"` and passes through the built-in
runner:

```sh
npm run dev -- run examples/scenarios/protocol-ping-liveness.json
```

See [protocol liveness](/docs/fault-tools/#protocol_ping_liveness) for
arguments, result fields, and local Inspector steps.

## Progress notification assertions

The built-in runner records progress numbers delivered to the client's callback for each call.
Use `expect.progressValues` to check their order. For example, `invalid_progress` with
`regressing-progress` sends two notifications before its response:

```json
{
	"name": "regressing progress",
	"call": { "tool": "invalid_progress", "args": { "variant": "regressing-progress" } },
	"expect": { "outcome": "success", "progressValues": [2, 1] }
}
```

An empty array means the callback received no values; it does not prove that no notification was
sent. The unknown-token and after-completion examples use `[]` because the built-in client
ignores those notifications. Use a transport trace to check the wire-level fault. The assertion
accepts up to 16 nonnegative, finite values and is unavailable with `--target`: external adapters
do not report progress callbacks. See [invalid_progress](/docs/fault-tools/#invalid_progress).

## Observer verification

Use `observe` to make a separate call after the primary path. The calls are sequential and share the same MCP client connection.

```json
{
	"name": "server remains responsive after a delay",
	"call": { "tool": "delay", "args": { "delayMs": 250 } },
	"timeoutMs": 1000,
	"expect": { "outcome": "success" },
	"observe": {
		"call": { "tool": "ping", "args": {} },
		"timeoutMs": 1000,
		"expect": {
			"outcome": "success",
			"result": { "isError": false, "textContains": "\"status\":\"ok\"" }
		}
	}
}
```

The observer runs even if the primary call errors or times out. An observer timeout, connection failure, or thrown error always fails verification.

For malformed responses, expect a primary `error` and use `ping` as the observer to confirm the fault
did not affect later calls. A protocol error is not a valid tool result with `isError: true`, so do
not add result assertions to that primary call. See the
[malformed-message example](/docs/fault-tools/#run-from-the-cli).

For duplicate responses, expect the primary call to succeed and use `ping` as the observer to
confirm the connection remains usable. The scenario runner records the first tool result; use MCP
Inspector or client diagnostics to verify how a client handles the second response. See the
[duplicate-response example](/docs/fault-tools/#duplicate_response).
