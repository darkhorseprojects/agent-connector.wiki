# Agent Connector

Agent Connector (`agc`) is a Discord front end for [Portable Agents](https://github.com/darkhorseprojects/portable-agents). It routes authorized Discord messages and `/agent` commands to configured agent policies, then delivers completed agent turns back to Discord. The selected agent owns its behavior and interprets its own configuration; Connector is not a general-purpose agent or a guarantee that a configured agent is safe.

## Wiki guide

- [Configuration](Configuration) — policies, routes, permissions, and per-call overrides
- [Routing and requests](Routing-and-Requests) — message eligibility, images, concurrency, and output
- [Discord Import](Discord-Import) — scoped Discord operations available to Lua agents
- [Security and operations](Security-and-Operations) — credentials, limits, diagnostics, and deployment notes
- [Development](Development) — build and local workflow

## Quick start

Install `agc`, `agent`, and the matching Lua 5.5 shared library. Place built-in packages in the platform's application-data directory, configure `ac.yaml`, then run:

```sh
agc connect .
agc check .
agc run .
```

`connect` validates the bot token, registers the global `/agent` command, and stores credentials in the operating system's credential store. Add explicit member, channel, or guild routes before expecting messages to be accepted.

See the [Agent Connector repository](https://github.com/darkhorseprojects/agent-connector) and [Portable Agents](https://github.com/darkhorseprojects/portable-agents) for source and runtime details.
