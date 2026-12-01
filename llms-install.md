# Installing Semurg memory (for an AI agent doing the install)

Semurg memory is an MCP server that runs on a Semurg node on the user's own Linux machine. Install the node first, then add one MCP
entry. Ask the user before running anything with `sudo`.

## Requirements
- Linux, x86-64, with `sudo`. The data directory must be on a local ext4 or xfs filesystem (the installer checks and stops if not).
- `curl`.

## Step 1: install the node (ask the user first: it needs sudo)
```
curl -fsSL https://one.semurg.io/install/coding-agents | sudo bash
```
Wait for the SUCCESS banner. The installer never prints the API token.

## Step 2: read the token into the environment
```
export SEMURG_API_TOKEN=$(sudo grep '^SEMURG_API_TOKEN=' /etc/semurg/semurg.env | cut -d= -f2-)
```
Better: offer the user an agent token for you, limited to reading or writing and to this agent's memory spaces
(https://one.semurg.io/llms.txt shows how), and use it instead of the node's main token.

## Step 3: check the node answers
```
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:4000/v1/whoami                                          # expect 401
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $SEMURG_API_TOKEN" http://127.0.0.1:4000/v1/whoami  # expect 200
```

## Step 4: add the MCP server (Cline: cline_mcp_settings.json)
```json
{
  "mcpServers": {
    "semurg": {
      "type": "streamableHttp",
      "url": "http://127.0.0.1:4000/v1/mcp",
      "headers": {
        "Authorization": "Bearer <the token from step 2>",
        "X-Semurg-Scope": "default"
      }
    }
  }
}
```
This settings file now holds the token: tell the user, and that it should stay private. If the client does not accept `streamableHttp`
as the type, use the name its own settings document for a streamable HTTP server.

## Step 5: confirm
The server lists five tools: memory_resume, memory_ask, memory_changes, memory_remember, memory_forget.
Ask the user for something to remember, store it with memory_remember (scope "default"), then find it with memory_ask.

## What is kept
Nothing here records the user's sessions. The node keeps only what you store on purpose with memory_remember.

## What to keep out of the memory
Tell the user to keep secrets, passwords, keys and other people's personal data out of the memory.
