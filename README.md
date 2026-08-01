# Obriym CRM for Claude Code

Connect Claude Code to [Obriym CRM](https://obriym-crm.com) through the secure production [Obriym CRM MCP server](https://obriym-crm.com/en/integrations/mcp).

This is a configuration-only Claude Code plugin. It contains the remote MCP connection and safe operating guidance; it does not contain Obriym CRM application or server code, a local MCP server, a proxy, telemetry, or background processes.

## Capabilities

Subject to the signed-in user's workspace, role, scopes, plan, and the tools exposed by the server, Claude Code can:

- Search and inspect leads.
- Work with contacts and companies.
- Review deals and pipeline stages.
- Review and manage activities and tasks.
- Search and inspect customers.
- Find and inspect orders.
- Search and inspect products.
- Review dashboards and reports.
- Create or update permitted CRM records when the connected server supports the action and the requested change is confirmed.

The plugin does not charge cards, transfer money, issue refunds, or execute financial transactions.

## Prerequisites

- An Obriym CRM account.
- A Team or Scale workspace plan.
- The permissions and scopes required for the requested records and actions.
- A current version of Claude Code with plugin and remote MCP support.

## Authentication

Authentication uses the production server's OAuth sign-in flow. No API token, OAuth client secret, or static authorization header needs to be stored in this repository.

Claude Code receives only the access allowed by the signed-in user's Obriym CRM workspace, role, and scopes. OAuth credentials are handled by Claude Code and the Obriym CRM production OAuth/MCP infrastructure.

## Installation after directory publication

If Anthropic chooses to list this plugin in the official marketplace, install it with:

```text
/plugin install obriym-crm@claude-plugins-official
```

This command will become available only after Anthropic has approved and listed the plugin. Until then, use local testing.

## Local testing before publication

From the repository root, start Claude Code with the plugin loaded:

```sh
claude --plugin-dir .
```

In Claude Code, run:

```text
/mcp
```

Select **Obriym CRM**, complete the OAuth sign-in in the browser, and approve the requested access. Do not paste an API token into the plugin files.

Validate the plugin structure and manifest before submission:

```sh
claude plugin validate . --strict
```

## Example requests

- "Review today's leads, deals, and overdue follow-up activities."
- "Find order 1234 and summarize its current CRM status."
- "Find this customer and review the CRM history available to me."
- "Show stalled deals and prepare follow-up activities for my confirmation."

Claude Code should search before acting when a target is ambiguous. Writes must respect the connected workspace and permissions and follow the confirmation guidance in the plugin skill.

## Troubleshooting

### Obriym CRM is not listed in `/mcp`

Confirm that Claude Code was started from the repository root with `claude --plugin-dir .`, then restart Claude Code or run `/reload-plugins`.

### OAuth sign-in is required

Run `/mcp`, select Obriym CRM, and follow the browser sign-in flow. The plugin intentionally contains no static credentials or authorization headers.

### A tool is missing or an action is denied

Available tools depend on the production MCP server. Access also depends on the workspace plan, the user's role, and granted scopes. Ask a workspace owner to review access or contact support if an expected capability is unavailable.

### A write fails

Review the server's validation or permission error. Do not retry a failed write without resolving the error and confirming the intended change.

## Security and privacy

- [Privacy information](PRIVACY.md)
- [Security policy](SECURITY.md)
- [Obriym CRM Privacy Policy](https://obriym-crm.com/en/privacy)
- [Obriym CRM MCP documentation](https://obriym-crm.com/en/integrations/mcp)

Do not commit credentials, OAuth data, access tokens, customer exports, or private workspace data to this repository.

## Support

Contact [crm@obriym.com](mailto:crm@obriym.com).

## License

[MIT](LICENSE)
