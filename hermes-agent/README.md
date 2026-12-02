# Hermes Agent

[Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research, run as its gateway with the
OpenAI-compatible [API server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server)
(`/v1/chat/completions`, `/v1/models`, `/health`) on the server's primary port.

Image: `ghcr.io/angwdev/yolks:hermes` ([source](https://github.com/angwdev/yolks/tree/master/hermes)), amd64 and arm64.

## Setup

1. Admin → Eggs → Import Egg → `egg-hermes-agent.json`.
2. Give the server an allocation on a **private** IP, such as the Wings Docker gateway `172.18.0.1`: the agent has a
   shell and file access inside its container, and anyone with the API key can drive it.
3. Startup variables:
   - **API Server Key** (required, 16+ characters): `openssl rand -hex 32`.
   - **Model Provider / Model / Provider API Key**: for example `openrouter`, a model id from <https://openrouter.ai/models> and an
     OpenRouter key. OAuth providers (`nous`, `openai-codex`) need `hermes auth add <provider>` once from the console
     instead of a key.
   - **MMCP URL / MMCP Token** (optional): connect [MMCP](https://github.com/angwdev/mmcp) as an MCP server.

Hermes keeps everything in the server folder: `config.yaml`, `.env`, `SOUL.md`, sessions, memories, skills, logs.
The variables above are applied to `config.yaml` on every start; empty ones leave the file alone. Hermes loads
`.env` with override, so a key written there wins over the panel variable.

## Using it as MMCP's LLM

In `plugins/MMCP/config.yml` on the Minecraft server:

```yaml
llm:
  enabled: true
  provider: openai
  base-url: http://172.18.0.1:<hermes port>/v1
  model: hermes-agent          # the API Model Name variable
  tool-mode: remote            # Hermes runs MMCP's tools through its own MCP connection
```

Put the API Server Key in `OPENAI_API_KEY` (or `llm.api-key`), then `/mmcp reload`.
