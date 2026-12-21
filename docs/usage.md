# Using GetCustomers

GetCustomers works through the agent you already use. You ask Claude Code or Codex for the work, and your agent calls the local GetCustomers MCP server to find the brand's workspace, follow a playbook and save the finished document.

## Ask in plain words

Name the brand and the file you want used. For example:

```text
Use GetCustomers to turn last month's Meta ads export into next week's creative tests.
```

```text
Use GetCustomers to make a creative test plan for Acme Refills from my Meta ads export in ~/Downloads.
```

```text
Help me turn our DMs into sales.
```

```text
We have a crisis: our checkout is down while the ads are running.
```

Your agent then:

1. Finds the brand's workspace, or creates one after you confirm the name.
2. Imports the file you named into that workspace.
3. Picks the playbook, starts a run and reads the brand profile.
4. Writes the document in the playbook's template, runs its checks and saves it to the workspace.

The workspace shows each step as it happens. You do not need to keep it open.

## Workspaces

Each brand, product or client gets its own workspace with:

- a brand profile your agent reads before every run,
- the files you imported, such as ad report exports, contact lists, CSV, Markdown and text,
- runs, one per playbook you started,
- outputs, the saved documents, which export as Markdown or CSV.

Because everything for one brand sits in one place, later work builds on earlier work. A shoot brief can cite the creative test plan it follows instead of repeating it.

Open the workspace with `getcustomers open`. It runs on your Mac at `http://127.0.0.1:4319` or the next free port.

## Hand a run to your agent

You can also prepare a run in the workspace: choose the playbook, fill in the inputs, then choose **Hand off to agent** and paste the prompt it gives you into Claude Code or Codex, for example:

```text
Use GetCustomers to complete run run_7k2m9x4pqa.
```

Your agent saves the document to that run, and it appears under Outputs. If your agent is not connected yet, the note under the prompt links to Agent setup, and pasting a result stays as the fallback.

## Ad reports and other files

Your agent can import CSV exports (ad reports, CRM and contact lists), Markdown and plain text.

- Ad report exports from Meta, Google and TikTok are recognised with their spend, results and return totals.
- Exports from LinkedIn, Microsoft, Reddit, Snapchat, Pinterest, X, Amazon and Apple are read with spend, impressions and clicks.
- Title rows above the table and total rows are handled on import.

With an ads MCP server connected, your agent can read the live numbers instead of an export.

## With your other MCP servers

GetCustomers ships no connectors. When your agent has these kinds of MCP servers connected, the playbooks use them:

| Kind | Examples | Use |
|---|---|---|
| Ad platforms | Meta Ads, Google Ads | read |
| Analytics | Google Analytics (GA4), Tag Manager | read |
| Search data | Search Console | read |
| Web search and pages | your agent's own web search or browser | read |
| Store and marketplace | Shopify, marketplace seller tools | read |
| Image generation | image generation tools | create |
| Video generation | video generation and editing tools | create |
| Social scheduling | post schedulers | act |
| CRM | CRM and contact tools | act |
| Email and messaging | email, SMS and WhatsApp tools | act |

Your agent reads the data through your servers, and the playbook tells it what to analyse and what to write. Anything that would be published, sent or spent goes through your own servers, and only after you approve that step in your agent. GetCustomers itself never posts, sends or spends.

## When a plan spends money, contacts people or goes public

30 playbooks end with an "If this happens" table: the signal to watch, what to do first, who decides and by when. When something does go wrong, the crisis response playbook covers complaint waves, outages, stockouts, wrong prices and ad account restrictions with severity levels, a pause list and statements. Your agent drafts the response. Pausing, posting and replying stay your steps.

See the full list in the [playbook catalog](playbooks.md).
