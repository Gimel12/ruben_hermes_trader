# ruben_option_trader

A shareable [Hermes Agent](https://hermes-agent.nousresearch.com) profile distribution — an
autonomous options-trading assistant running on **grok-4.3**, bundled with a large skills
catalog and two MCP integrations:

- **higgsfield** — image / video generation
- **postiz** — social media scheduling

## Install

```bash
hermes profile install github.com/Gimel12/ruben_hermes_trader --alias
```

Then provide your own API keys:

```bash
cp ~/.hermes/profiles/ruben_option_trader/.env.EXAMPLE ~/.hermes/profiles/ruben_option_trader/.env
# edit .env and paste your real keys
```

Run it:

```bash
ruben_option_trader chat
```

## Required / optional keys

| Variable | Required | Purpose |
|---|---|---|
| `XAI_API_KEY` | yes | grok-4.3 model access |
| `OPENAI_API_KEY` | no | auxiliary tasks / fallbacks |
| `POSTIZ_API_KEY` | no | postiz MCP (social scheduling) |
| `MCP_HIGGSFIELD_API_KEY` | no | higgsfield MCP (image/video) |

## Update

```bash
hermes profile update ruben_option_trader
```

Your memories, sessions, `.env`, and local config tweaks are preserved across updates.

## What's included

`SOUL.md`, `config.yaml`, the `skills/` catalog, and `mcp` server definitions (inside
`config.yaml`). User data — memories, sessions, auth tokens, and secrets — is **not**
shipped.
