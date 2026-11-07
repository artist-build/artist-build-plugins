# Artist Build for AI agents

Run Artist Build from Grok Bot, Grok Build, ChatGPT, Claude, Codex, Cursor or
any agent that speaks MCP. The agent gets the same tools as Scooter, acting as you, with your
role and your artists.

- **MCP server:** `https://artist.build/api/mcp` (Streamable HTTP)
- **Sign-in:** OAuth. Your agent opens Artist Build in the browser, you sign in,
  choose the workspace, and approve. Nothing to copy or paste.
- **Or a token:** a personal connection token from Settings, sent as
  `Authorization: Bearer <token>`, for agents without OAuth support.

By default the agent prepares changes and you approve them in Artist Build.
You can let a connection apply changes without your review on the sign-in
screen, in Settings > Scooter > Connect an AI agent, or by asking the agent
(it sends you a link to confirm; an agent can never grant itself that). Ask it
to go back to approval and it switches straight away. Viewers and bookkeepers
always approve in the app.

Disconnect any connection in Settings and it stops at once. A connection never
outlives your membership: remove someone from the workspace, or change their
role, and their agents follow on the next request.

## Connect with sign-in

### Claude app (desktop)

1. Open Customize, then Connectors. (Team and Enterprise: a workspace owner
   adds it once under Organization settings, then Connectors, then Add, then
   Custom, then Web; everyone else then finds it under Customize, Connectors.)
2. Choose `+`, then Add custom connector. Name it Artist Build, paste
   `https://artist.build/api/mcp` as the remote MCP server URL, and choose Add.
3. Choose Connect, then choose the workspace and press Allow in the browser.
4. In a Code tab session, choose `+` next to the prompt box, then Connectors,
   and make sure Artist Build is on.

### Codex app (desktop)

1. Open Settings, then MCP servers, then Add server.
2. Name it `artist-build`, choose Streamable HTTP, paste
   `https://artist.build/api/mcp` as the URL, and save.
3. Choose Restart, then Authenticate, then choose the workspace and press Allow.

### Grok Bot

Grok Bot adds servers from the chat. Send it:

> Add a custom server named Artist Build with the URL https://artist.build/api/mcp

Confirm the name and URL it shows, press Authorize on the card it posts, then
choose the workspace and press Allow. Once Artist Build is in Grok's plugin
catalog you can also add it from Plugins.

### Grok Build (terminal)

```bash
grok mcp add --transport http artist-build https://artist.build/api/mcp
```

Then type `/mcps` in Grok Build, choose `artist-build`, and press `i` to sign in.

### ChatGPT

Go to chatgpt.com/plugins, choose `+`, then Add custom MCP server. Name it
Artist Build and paste `https://artist.build/api/mcp` under Connection,
choose OAuth if it asks, then Create as a plugin. Install it, sign in when
asked, and type `@` in a new conversation to use it. ChatGPT cannot send a
token, so it always signs in.

### Claude Code (terminal)

```bash
claude mcp add --transport http --scope user artist-build https://artist.build/api/mcp
```

`--scope user` makes it available in every project. Then start Claude Code,
run `/mcp`, choose artist-build, choose Authenticate and sign in. Or install this folder as a
Claude Code plugin.

### Codex (terminal)

```bash
codex mcp add artist-build --url https://artist.build/api/mcp
```

```bash
codex mcp login artist-build
```

Check it with `codex mcp list`. The Codex app and IDE extension share this
setting; restart them if they were open.

### Cursor

```json
{ "mcpServers": { "artist-build": { "url": "https://artist.build/api/mcp" } } }
```

Cursor shows a Connect button for the server; sign in there.

## Connect with a token instead

Create a token in Settings > Scooter > Connect an AI agent. It is shown once,
with copy-ready setup for each agent, for example:

```bash
claude mcp add --transport http --scope user artist-build https://artist.build/api/mcp --header "Authorization: Bearer <your token>"
```

## What the agent can do

Everything Scooter can: query the whole workspace, read and search deals,
artists, brands, contacts, campaigns, contracts, Xero invoices, statements,
Gmail and meetings, and change the CRM through reviewable batches it can apply
and undo. It also gets `upload_file` for spreadsheets it has locally.

Not over MCP: starting a history backfill, which spends bulk credits. The agent
can estimate one; you start it in the app.

Every change is recorded against you and shows in Scooter's changes. Most can
be undone for seven days; deletions and sent emails cannot.

## Network and credentials

The plugin only connects to `https://artist.build/api/mcp`. It ships no code,
hooks or commands: an MCP server URL, a skill describing the tools, and these
manifests. Sign-in is OAuth in your browser; nothing is stored by the plugin.

## Licence

MIT. See `LICENSE`.
