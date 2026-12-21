# MCP tool reference

The GetCustomers MCP server runs on your Mac. Your agent starts it with `getcustomers mcp` and talks to it over stdio. It registers 15 tools in three groups.

| | |
|---|---|
| Transport | stdio, started by your agent |
| Authentication | None on the MCP connection. The license is activated once per computer. |
| Package | A ZIP download after purchase, macOS only. Not published on npm or PyPI. |
| Tested clients | Claude Code and Codex |

## Read

| Tool | What your agent uses it for |
|---|---|
| `list_workspaces` | Lists the brand workspaces on this computer. |
| `get_brand_profile` | Reads a workspace's brand profile before a run. |
| `list_files` | Lists the files imported into a workspace, with their detected format, rows, date range and totals. |
| `list_outputs` | Lists the documents saved in a workspace, newest first. |
| `read_source` | Reads the text of an imported file, page by page. |
| `read_output` | Reads a document saved earlier, so a new document can cite it instead of repeating it. |
| `read_reference` | Reads a file a playbook lists in its references, such as a sector example. |

## Playbooks and runs

| Tool | What your agent uses it for |
|---|---|
| `list_workflows` | Finds playbooks by marketing area, channel or search term, with what each one needs and writes. |
| `get_workflow` | Opens a playbook: its inputs, steps, output template and quality checks, with the rules the document must meet. |
| `create_run` | Starts a run of a playbook with its inputs, files and earlier documents, or reports the required inputs that are still missing. |
| `get_run` | Reads a run you prepared in the workspace or one your agent started: the brief, inputs, attached files and earlier documents. |

## Write

| Tool | What your agent uses it for |
|---|---|
| `create_workspace` | Creates a workspace for a brand, product or client, only after you asked for it or confirmed the name. |
| `import_file` | Copies a file you named from your Mac into a workspace: CSV exports, Markdown or plain text. The original is not changed. |
| `save_output` | Saves the finished document to its run after it passes the playbook's checks. Markdown by default, CSV for a plain table. |
| `update_brand_profile` | Changes fields of the brand profile, only after you approve the exact changes. |

The write tools change only your local workspace. None of them posts, sends, spends or contacts anyone.

## Connect the server

The installer offers these commands. You can also run them yourself:

```bash
claude mcp add --scope user getcustomers -- ~/.local/bin/getcustomers mcp
codex mcp add getcustomers -- ~/.local/bin/getcustomers mcp
```

`getcustomers connect` does the same for both agents, and `getcustomers doctor` runs an MCP self-test. See the [install guide](install.md).
