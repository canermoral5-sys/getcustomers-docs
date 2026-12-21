# Install GetCustomers

What you download after purchase, what the installer changes on your Mac, and how to connect Claude Code or Codex.

## Requirements

- A Mac. GetCustomers runs on macOS only.
- Node.js 22.13 or newer. GetCustomers uses the SQLite module built into Node.js, which arrived in 22.13.
- Claude Code or Codex (CLI or app), signed in with your own account. Both connect local MCP servers.

## 1. Download

After payment, Creem emails you a download link and your license key, sent to the address you used at checkout. Check spam if it is not there. Both are also in the [Creem customer portal](https://creem.io/portal/login): sign in with the same email.

The download is one file, `getcustomers-<version>.zip`:

```text
getcustomers-<version>/
  install.sh            installer for macOS
  INSTALL.md            short install guide
  app/                  the getcustomers command, local server, MCP server and workspace (no npm install needed)
  skills/getcustomers/  the playbooks, read only by the MCP server
  LICENSES/             third-party notices and licence texts
```

## 2. Run the installer

Open Terminal in the unzipped folder and run:

```bash
./install.sh
```

If macOS dropped the file's permission to run, use `sh install.sh` instead.

The installer:

- Checks that this is a Mac with Node.js 22.13 or newer and stops with a clear message if not. It also looks where the Node.js installers put it when Terminal cannot find it.
- Copies `app/` and `skills/` to `~/Library/Application Support/GetCustomers`. A reinstall replaces only those two folders and keeps your brand data, settings, license and device key.
- Adds the `getcustomers` command at `~/.local/bin/getcustomers`. If that folder is not on your `PATH`, it offers to add it to `~/.zshrc`.
- Offers to connect Claude Code and Codex. It only reads their settings files and makes the change with each tool's own command, so your other settings stay as they are:

  ```bash
  claude mcp add --scope user getcustomers -- ~/.local/bin/getcustomers mcp
  codex mcp add getcustomers -- ~/.local/bin/getcustomers mcp
  ```

  Nothing is copied into your agents' skills folders. The playbooks and their rules come through the MCP server.
- Opens the local workspace in your browser, on the License screen until you activate.

## 3. Activate and connect

Paste your license key on the License screen of the local workspace, or run `getcustomers activate` and type it at the masked prompt. Activation needs an internet connection once. After that GetCustomers checks the license online about once every 30 days and keeps working offline for up to 14 days without a connection.

The license key is never passed as a command-line argument, URL or environment variable, and it is never written to logs or to your agent's context.

Then open the Agent setup screen, connect Claude Code or Codex if the installer did not, and run the connection check. From a terminal, `getcustomers connect claude` or `getcustomers connect codex` does the same, and `getcustomers doctor` checks the result.

Next: [Using GetCustomers](usage.md).

## Commands

| Command | What it does |
|---|---|
| `getcustomers open` | Starts the local workspace in the background on `http://127.0.0.1:4319` (or the next free port) and opens your browser. Reuses a running one. |
| `getcustomers stop` | Stops the local workspace. |
| `getcustomers activate` | Asks for your license key with a masked prompt and activates this computer. |
| `getcustomers status` | Shows the version, folders, workspace URL, license state, an available update and connected agents. |
| `getcustomers connect` | Registers the MCP server for Claude Code and Codex. `connect claude` or `connect codex` does one of them. |
| `getcustomers doctor` | Checks macOS, Node.js, your `PATH`, the data folder, the database, the playbooks, an MCP self-test, your agents' entries and the license. Each failed check names its fix. |
| `getcustomers update` | Installs the newest version after you confirm. It checks the download's signature and puts the old version back if the new one does not start. |
| `getcustomers uninstall` | Removes the app, the `getcustomers` command, the `PATH` line it added and your agents' entries for it. Your brand data stays unless you choose to delete it. |
| `getcustomers mcp` | Starts the MCP server on stdio. Your agent runs this; you normally don't. |
| `getcustomers version` | Prints the version. |

## Updates

Updates for every 1.x release are included. The app learns about a new version when it renews the license, about once a month, and shows it in the workspace and in `getcustomers status`. `getcustomers update` checks right away. Release notes are in [CHANGELOG.md](../CHANGELOG.md).

## If something goes wrong

- Run `getcustomers doctor` and read the first failed check. It names the fix.
- If the `getcustomers` command is not found, open a new terminal. If it is still missing, add `~/.local/bin` to your `PATH`.
- Moving to a new computer? One license activates one computer. Email support@getcustomershq.com for a manual license reset.

Still stuck? See [SUPPORT.md](../SUPPORT.md).
