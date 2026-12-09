# dharmikvibes-mcp: architecture

DharmikVibes only. This public repository holds descriptions and client packaging for three public read-only MCP servers. It contains no server code.

| Server | Source repo and host | Package here |
|---|---|---|
| DharmikStudio | studio-api (GitLab), `studio.dharmikvibes.com/mcp` | `plugins/dharmikstudio`, `servers/studio.server.json` |
| DivineAI | `dv-mcp-apps` container, `divineai-mcp.dharmikvibes.com` | `plugins/divineai`, `gemini/divineai`, `servers/divineai.server.json` |
| DharmikVibes Wellness | `dv-mcp-apps` Worker `workers/wellness-mcp`, `wellness.dharmikvibes.com/mcp/full` | `plugins/dharmikvibes-wellness`, `gemini/dharmikwellness`, `servers/wellness.server.json` |

## Data flow

Client (Claude, ChatGPT, Cursor, VS Code, Gemini CLI) -> `servers/*.server.json` or plugin connector entry -> streamable HTTP to the server above. The plugins add skills (answer rules: price wording, "indicative, confirmed on enquiry", no medical claims). `.claude-plugin/marketplace.json` lists the three plugins for `/plugin marketplace add`.

## Release

Edit the plugin or server manifest, bump the plugin version, merge to main. No CI and no deploy: servers are released from their own repos. The Official MCP Registry names are `com.dharmikvibes/studio`, `/divineai`, `/wellness`.
