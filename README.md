<p align="center"><img src="logo.png" alt="Pull Schema" width="96"></p>

# Pull Schema MCP server

[Pull Schema](https://pullschema.com/en) is where DBAs and data architects keep their data models: tables, columns, keys, procedures, subject areas and versions, with the data dictionary alongside. This is the remote [Model Context Protocol](https://modelcontextprotocol.io/) server that lets Claude, ChatGPT and other MCP clients read your models and write documentation back, for a DBA to review.

This repository only describes the connector. The server runs at Pull Schema; there is nothing to install or run locally.

| | |
|---|---|
| **Server URL** | `https://pullschema.com/mcp` |
| **Transport** | Streamable HTTP (remote) |
| **Authentication** | OAuth 2.1 with PKCE, Dynamic Client Registration (DCR) and Client ID Metadata Documents (CIMD) |
| **Official MCP Registry name** | `com.pullschema/pullschema` |
| **Databases in the models** | SQL Server, PostgreSQL, MySQL, Oracle, BigQuery, Snowflake |

## Connect

**Claude** (claude.ai or Claude Desktop): Settings → Connectors → Add custom connector, name it `Pull Schema` and paste `https://pullschema.com/mcp`. Sign in to Pull Schema when asked and approve access.

**ChatGPT** (chatgpt.com): Plugins → Add → Add custom MCP server, name it `Pull Schema` and paste `https://pullschema.com/mcp`. Sign in to Pull Schema when asked and approve access.

**Other MCP clients** (Claude Code, Cursor, VS Code and others that support remote servers): point them at `https://pullschema.com/mcp`; the client discovers the OAuth endpoints on its own.

Step-by-step guide: <https://pullschema.com/en/claude>

## Tools

Read tools:

| Tool | What it does |
|---|---|
| `list_models` | Lists the models in the account. |
| `model_coverage` | Shows how much of a model is already documented. |
| `describe_tables` | Returns table details: columns, keys, relationships and existing documentation. |
| `describe_subject_area` | Returns a whole subject area (a module of the model) in one call, with its context tables. |
| `list_routines` | Lists procedures, functions and triggers. |
| `describe_routines` | Returns the description and body of routines. |
| `search_model` | Searches tables, columns and routines by name or description. |
| `check_model` | Runs the model's checks and reports findings. |
| `list_versions` | Lists the saved versions of a model. |
| `version_diff` | Shows what changed between versions. |

Documentation tools (these write only after a preview):

| Tool | What it does |
|---|---|
| `preview_documentation` | Validates a documentation supplement and shows what would be written, with a stamp. |
| `write_documentation` | Writes the previewed documentation into the model. |

Text a DBA already wrote is never overwritten. Suggestions that change structure, such as corrections and implicit foreign keys, are left for the DBA to review in Pull Schema.

## Privacy and terms

- Privacy: <https://pullschema.com/en/privacidade>
- Terms: <https://pullschema.com/en/termos>
- Product: <https://pullschema.com/en>

Questions: contato@pullschema.com

Provided by e-Setorial Business Analytics.
