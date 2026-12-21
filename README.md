# GetCustomers

GetCustomers is a one-time marketing MCP with playbooks for Claude Code, Codex and other agents that works on its own or with the MCP servers you already use.

This repository is the public documentation: the install guide, the MCP tool reference, the playbook catalog, release notes and support. GetCustomers is commercial software sold at [getcustomershq.com](https://getcustomershq.com/). Its source code is not published here.

## What you get

- **58 playbooks** across 14 marketing areas and 44 channels, including 13 ad platforms. A playbook is a method your agent follows to write one document: the inputs to read, the steps and decisions, an output template and the checks to run before saving. See the [playbook catalog](docs/playbooks.md).
- **A local MCP server** with 15 tools. Claude Code or Codex starts it on your Mac over stdio. See the [tool reference](docs/mcp-tools.md).
- **A browser workspace** for each brand, product or client, with its profile, imported files, runs and saved documents. Documents export as Markdown or CSV.

GetCustomers writes the plans, briefs and reports. It ships no connectors, and it never posts, sends or spends anything itself. If you connect your own ads, analytics, search, image, video, scheduler or CRM MCP servers, the playbooks use them, and every publish, send or spend waits for your approval in your agent.

## How it works

1. Buy a license at [getcustomershq.com](https://getcustomershq.com/). Creem, the merchant of record, emails your download link and license key.
2. Run `./install.sh` in the unzipped folder. It installs the app and offers to connect Claude Code and Codex.
3. Paste your license key on the License screen of the local workspace, or run `getcustomers activate`.
4. Ask your agent for the work in plain words and name your file:

```text
Use GetCustomers to make a creative test plan for Acme Refills from my Meta ads export in ~/Downloads.
```

Your agent finds or creates the brand's workspace, imports the file, follows the matching playbook and saves the finished document in that workspace.

Step by step: [Install guide](docs/install.md) · [Using GetCustomers](docs/usage.md)

## Requirements

- A Mac. GetCustomers runs on macOS only.
- Node.js 22.13 or newer.
- Claude Code or Codex (CLI or app), signed in with your own account.

Tested with Claude Code and Codex. Other MCP clients that start local stdio servers may connect the same way, but they are untested.

## Pricing

A one-time license with no subscription. The launch price is $249 for the first 100 licenses, then $299 for the next 100, then $399. One license activates one computer, and updates for every 1.x release are included. There is no free trial. The interactive demo on the website shows the documents your agent writes for a sample brand. The current price is on [getcustomershq.com](https://getcustomershq.com/#pricing).

Not included: your Claude or Codex plan, ad spend and any third-party tools you connect.

## Your data

Brand profiles, files, runs and outputs stay in a local folder on your Mac. There is no GetCustomers account. Data your agent reads during a run becomes part of your Claude Code or Codex session under your own plan.

After activation, GetCustomers checks the license online about once every 30 days and keeps working offline for up to 14 days between checks.

## Support

- Bug reports and playbook requests: [open an issue](https://github.com/canermoral5-sys/getcustomers-docs/issues/new/choose). This repository is public, so never paste your license key, customer data or private brand files.
- Orders, invoices, license resets and anything private: email support@getcustomershq.com. See [SUPPORT.md](SUPPORT.md).
- Security reports: see [SECURITY.md](SECURITY.md).

## Links

- Website and interactive demo: [getcustomershq.com](https://getcustomershq.com/)
- Install guide on the website: [getcustomershq.com/install](https://getcustomershq.com/install/)
- Support page: [getcustomershq.com/support](https://getcustomershq.com/support/)
- Machine-readable summary: [llms.txt](https://getcustomershq.com/llms.txt)
- LinkedIn: [GetCustomers](https://www.linkedin.com/company/getcustomershq/)
- Legal: [Terms](https://getcustomershq.com/terms/) · [Privacy](https://getcustomershq.com/privacy/) · [Refunds](https://getcustomershq.com/refunds/)

Built by Caner Moral. Platform and agent names belong to their owners. GetCustomers is not affiliated with Anthropic or OpenAI.

## About this repository

The documentation here is © 2026 GetCustomers, all rights reserved. GetCustomers itself is licensed under its [Terms](https://getcustomershq.com/terms/).
