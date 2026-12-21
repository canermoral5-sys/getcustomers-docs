# Security

If you find a security problem in GetCustomers, such as a flaw in the installer, the update process, the license check or the local server, report it privately.

- Email support@getcustomershq.com with "Security" in the subject.
- Describe the problem, the version (`getcustomers version`) and the steps to reproduce it.
- Do not open a public issue, and do not include your license key.

Please give us a chance to fix the problem before you share details publicly.

## How GetCustomers handles your data

- Brand profiles, files, runs and outputs stay in a local folder on your Mac. There is no GetCustomers account.
- The license key is never passed as a command-line argument, URL or environment variable, and it is never written to logs or to your agent's context.
- `getcustomers update` checks the download's signature and puts the old version back if the new one does not start.
- The MCP server runs only on your Mac, started by your agent over stdio. Its write tools change only your local workspace.
