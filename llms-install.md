# Installing the StrikerAPI MCP server

StrikerAPI is a hosted (remote) MCP server over Streamable HTTP. There is nothing to clone, build or run locally.

## Rules for an AI agent setting this up

- Do not ask the user for their API key, and do not ask them to paste it into this chat.
- Never print the key, and never write it into a file that may be committed (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, a repo's settings). A config file may name the environment variable (`STRIKERAPI_API_KEY`), never hold the key.
- Do not put the key in the URL. URLs end up in logs and shell history.
- Prefer sign-in (step 1): there is no key to handle. Use a key (step 2) only where the client cannot sign in, and let the person set it.

## 1. Connect with sign-in (no key)

The person signs in, or creates a free account (500 credits every month, no card) at https://strikerapi.com/signup, in their browser.

### Claude Code

```bash
claude mcp add --transport http --scope user strikerapi https://mcp.strikerapi.com/mcp
```

Then run `/mcp`, pick `strikerapi` and choose sign in (or run `claude mcp login strikerapi` in a terminal).

### Codex

```bash
codex mcp add strikerapi --url https://mcp.strikerapi.com/mcp
codex mcp login strikerapi
```

### Claude Desktop and claude.ai

Customize, Connectors, Add custom connector, paste `https://mcp.strikerapi.com/mcp` and sign in. This is the simplest route and the person does it in the app. If you edit the config file instead (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS, `%APPDATA%\Claude\claude_desktop_config.json` on Windows), the bridge below signs in the first time it runs:

```json
{
  "mcpServers": {
    "strikerapi": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.strikerapi.com/mcp"]
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json`. Cursor signs in the first time the server is used.

```json
{
  "mcpServers": {
    "strikerapi": {
      "url": "https://mcp.strikerapi.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`. VS Code signs in the first time the server starts.

```json
{
  "servers": {
    "strikerapi": {
      "type": "http",
      "url": "https://mcp.strikerapi.com/mcp"
    }
  }
}
```

### Gemini CLI

Add to `~/.gemini/settings.json`, then run `/mcp auth strikerapi` in Gemini CLI:

```json
{
  "mcpServers": {
    "strikerapi": {
      "httpUrl": "https://mcp.strikerapi.com/mcp"
    }
  }
}
```

### Cline

Add to `cline_mcp_settings.json` and use the server's authorize (sign-in) action in Cline's MCP servers list. If your Cline version has no sign-in for remote servers, use step 2.

```json
{
  "mcpServers": {
    "strikerapi": {
      "type": "streamableHttp",
      "url": "https://mcp.strikerapi.com/mcp",
      "disabled": false
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "strikerapi": {
      "serverUrl": "https://mcp.strikerapi.com/mcp"
    }
  }
}
```

## 2. Only if the client cannot sign in: a key the person sets

The person creates a key at https://strikerapi.com/dashboard/keys (it starts with `sk_live_`) and keeps it out of this conversation. The config you write only names the variable or the client's secret prompt.

Environment variable: the person adds `export STRIKERAPI_API_KEY=<their key>` to their own shell profile or secret manager and restarts the client. You do not run that line for them and you do not see the value.

### Claude Code (`.mcp.json`, safe to commit: it holds only the variable name)

```json
{
  "mcpServers": {
    "strikerapi": {
      "type": "http",
      "url": "https://mcp.strikerapi.com/mcp",
      "headers": { "x-api-key": "${STRIKERAPI_API_KEY}" }
    }
  }
}
```

Do not use `claude mcp add --header "x-api-key: <key>"`: it stores the key in plain text in the user config.

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.strikerapi]
url = "https://mcp.strikerapi.com/mcp"
bearer_token_env_var = "STRIKERAPI_API_KEY"
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "strikerapi": {
      "url": "https://mcp.strikerapi.com/mcp",
      "headers": { "x-api-key": "${env:STRIKERAPI_API_KEY}" }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

VS Code asks the person for the key in its own password prompt the first time the server starts and stores it in its secret storage:

```json
{
  "inputs": [
    { "type": "promptString", "id": "strikerapi-api-key", "description": "StrikerAPI API key", "password": true }
  ],
  "servers": {
    "strikerapi": {
      "type": "http",
      "url": "https://mcp.strikerapi.com/mcp",
      "headers": { "x-api-key": "${input:strikerapi-api-key}" }
    }
  }
}
```

### Cline and Claude Desktop (no variable syntax)

Write the entry with the text `YOUR_API_KEY` left exactly as it is and tell the person to replace it themselves, in their own editor. These two files are in the user's own application folder, not in a project. In Cline add `"headers": { "x-api-key": "YOUR_API_KEY" }` to the entry above. In Claude Desktop add `"--header", "x-api-key:YOUR_API_KEY"` to `args`.

## 3. Check it works

Call `list_teams`. It costs 1 credit and confirms the connection. If it fails with an authentication error, tell the person to sign in again, or to check that `STRIKERAPI_API_KEY` is set in the shell that launched the client. Do not ask for the key.
