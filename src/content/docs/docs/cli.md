---
title: CLI
description: Commands, reporting flags, and exit codes.
---

## `demo`

```sh
npx mcp-failure-lab demo
```

Runs the built-in deterministic delay scenario through the real execution path.

## `serve`

```sh
npx mcp-failure-lab serve
```

Starts the MCP server over stdio and waits for a client.

Select Streamable HTTP explicitly:

```sh
npx mcp-failure-lab serve --transport http
```

| Option        | Default     | Description              |
| ------------- | ----------- | ------------------------ |
| `--transport` | `stdio`     | `stdio` or `http`        |
| `--host`      | `127.0.0.1` | HTTP bind host           |
| `--port`      | `3000`      | HTTP listener port       |
| `--path`      | `/mcp`      | Streamable HTTP endpoint |

`--host`, `--port`, and `--path` require `--transport http`.

## `faults`

Run these commands from a current Failure Lab source checkout. [Source setup](/docs/development/)

```sh
npm run --silent dev -- faults
npm run --silent dev -- faults --json
```

The text catalog lists the bundled tools with their descriptions, supported transports, parameters,
defaults, and limits. Both forms print to stdout and exit with code `0` without starting an MCP server.
An unsupported argument prints usage to stderr and exits with code `1`.

The JSON output has `schemaVersion: 1` and a `faults` array sorted by tool name. Each entry has
`name`, `description`, `transports`, `parameters`, and `limits`. Transport values are `stdio`
and `http`. The `parameters` field is a Draft 7 JSON Schema with argument names in `properties`.
The schema lists mandatory arguments in `required` when present and describes defaults, ranges,
and enum values. The `limits` object contains additional numeric limits when they apply. The
optional `notes` field describes requirements such as a legacy HTTP session.

For example, use `jq` to print the schema for `delayMs`.

```sh
npm run --silent dev -- faults --json |
  jq '.faults[] | select(.name == "delay") | .parameters.properties.delayMs'
```

See [Fault Tools](/docs/fault-tools/) for activation and transport behavior.

## `run`

```sh
npm run dev -- run examples/scenarios/delay-success.json
npm run dev -- run examples/scenarios/malformed-message.json
npm run dev -- run examples/scenarios/duplicate-response.json
npm run dev -- run examples/scenarios/delay-success.json --report json
npm run --silent dev -- run examples/scenarios/delay-success.json --report junit > junit.xml
npm run dev -- run path/to/scenario.json --target path/to/target.json
```

Without `--target`, the command uses the built-in Failure Lab server. With `--target`, it resolves
the configured adapter and runs against an external MCP server. See
[External MCP targets](/docs/external-targets/).

The malformed-message example expects a protocol error followed by a successful observer call.
See [Fault Tools](/docs/fault-tools/#malformed_message) for its inputs and expected output.

| Option     | Default   | Description                        |
| ---------- | --------- | ---------------------------------- |
| `--report` | `console` | `console`, `json`, or `junit`      |
| `--target` | none      | External target configuration file |

## Reporting

Console is the default. Pass `--report json` for structured data or `--report junit` for JUnit XML.
JUnit output is written to stdout.

## Exit codes

These codes apply to `run`.

| Code | Meaning                                         |
| ---- | ----------------------------------------------- |
| `0`  | All expectations passed                         |
| `2`  | Scenario ran, but one or more assertions failed |
| `1`  | Scenario could not be loaded or executed        |

JSON command error codes are `invalid_arguments`, `scenario_load_failed`, `target_load_failed`, and
`scenario_execution_failed`. JUnit represents the same command failures as `<error>` results.
