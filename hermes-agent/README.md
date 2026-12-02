# Hermes Agent

[Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research, run from the panel: chat with it in the
console, and optionally run its gateway (messaging platforms, cron, and the OpenAI-compatible
[API server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server) on the primary port).

Image: `ghcr.io/angwdev/yolks:hermes` ([source](https://github.com/angwdev/yolks/tree/master/hermes)), amd64 and arm64,
built on the official [`nousresearch/hermes-agent`](https://hermes-agent.nousresearch.com/docs/user-guide/docker)
image. Hermes keeps everything in `.hermes/` (the normal `~/.hermes` layout): `config.yaml`, `.env`, `SOUL.md`,
sessions, memories, skills, logs.

## Setup

1. Admin → Eggs → Import Egg → `egg-hermes-agent.json`.
2. Give the server an allocation on a **private** IP, such as the Wings Docker gateway `172.18.0.1` (`127.0.0.1` on
   the node): the agent has a shell and file access inside its container.
3. Startup variables: **Model Provider**, **Model** and **Provider API Key** (for example `openrouter`, an id from
   <https://openrouter.ai/models> and an OpenRouter key). OAuth providers (`nous`, `openai-codex`): run
   `!hermes auth add <provider>` in the console instead.

## Console

Each line typed in the console is a message to Hermes; the reply streams back with the tools it calls. With the
gateway off it runs through `hermes chat` (a named session); with the gateway on, through the API server.

| Input | Does |
|---|---|
| `/new` | start a new conversation |
| `/stop` | abandon the reply in progress |
| `!<command>` | run a command in the container, e.g. `!hermes doctor`, `!hermes config set model.default <id>` |
| `/help` | this list |

**Console Chat** `0` turns it off.

## Gateway

**Gateway** `1` also runs `hermes gateway run`: messaging platforms configured in `.hermes/`, cron jobs, and the API
server on the server's primary port. **API Server Key** is generated on the first gateway start if empty.

## Settings sync

Model Provider, Model, Provider Base URL, Provider API Key, API Server Key, API Model Name, MMCP URL and MMCP Token
are kept in sync with Hermes' own settings (`config.yaml`, `.hermes/.env`), both ways:

- At start, whichever side changed since the last sync wins (the panel if both did). An empty value never clears
  the other side.
- While running, a change made in Hermes (`!hermes config set ...`, `hermes auth`, editing the files) updates the
  panel variable, and a variable changed in the panel reaches Hermes within 15 s (gateway settings need a restart).
- Sync back to the panel needs **Panel URL** and **Panel API Key**: a client API key (Account → API Credentials) of a
  user who can edit this server's startup. Without them, the panel → Hermes direction still applies at every start.

## Using it as MMCP's LLM

Set **Gateway** to `1`, and **MMCP URL** / **MMCP Token** so Hermes has MMCP's tools. Then in
`plugins/MMCP/config.yml` on the Minecraft server:

```yaml
llm:
  enabled: true
  provider: openai
  base-url: http://172.18.0.1:<hermes port>/v1
  model: hermes-agent          # the API Model Name variable
  tool-mode: remote            # Hermes runs MMCP's tools through its own MCP connection
```

Put the API Server Key in `OPENAI_API_KEY` (or `llm.api-key`), then `/mmcp reload`.
