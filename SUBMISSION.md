# Anthropic Plugin Directory Submission

Use this internal checklist when preparing the Anthropic submission. Do not commit reviewer credentials, access tokens, OAuth secrets, or private test data.

## Form values

**Plugin repository**

https://github.com/SerhiiOberemchuk/obriym-crm-claude-plugin

**Repository path**

Leave blank — the plugin is located at the repository root.

**Plugin homepage**

https://obriym-crm.com/en/integrations/mcp

**Plugin name**

Obriym CRM

**Plugin description**

Connect Claude Code to Obriym CRM through its secure remote MCP server. Search and manage permitted leads, contacts, companies, deals, activities, customers, orders, products, dashboards, reports, and workspace settings using the signed-in user's existing role and permissions.

## Example use cases

1. Review today's leads, deals, and overdue follow-up activities.
2. Find an order and summarize its current CRM status.
3. Search for a customer and review the available CRM history.
4. Find stalled deals and prepare follow-up activities after confirmation.
5. Create or update a permitted CRM record after explicit user confirmation.

## Submission checklist

- [ ] Repository is public.
- [ ] Plugin validates with `claude plugin validate . --strict`.
- [ ] OAuth login tested.
- [ ] MCP connection tested in Claude Code.
- [ ] Read-only tools tested.
- [ ] Write tools tested in a dedicated test workspace.
- [ ] No credentials committed.
- [ ] Privacy URL returns HTTP 200.
- [ ] Documentation URL returns HTTP 200.
- [ ] Support email works.
- [ ] Plugin description matches the tools actually exposed by the server.
- [ ] No payment execution capability is claimed.
- [ ] Screenshots and test credentials are supplied privately in the Anthropic form.

Anthropic controls review, approval, directory placement, and listing timing. Do not describe the plugin as published or approved until Anthropic has actually listed it.

Current Anthropic documentation states that form-based third-party submissions are reviewed for the `claude-community` marketplace. The `claude-plugins-official` marketplace is curated separately at Anthropic's discretion and has no application process. The official-marketplace installation command in the README is therefore intentionally conditional.
