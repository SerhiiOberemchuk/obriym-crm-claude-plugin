---
name: obriym-crm
description: Use Obriym CRM through its remote MCP server to search and manage permitted leads, contacts, companies, deals, activities, customers, orders, products, dashboards, reports, and workspace settings.
---

# Obriym CRM

- Use Obriym CRM tools only when the user asks to inspect or operate their CRM workspace.
- Respect the connected user's workspace, role, and scopes.
- Never assume the active workspace when a request could affect more than one workspace.
- Use `get_workspace_info` when workspace identity matters.
- Never switch workspaces without an explicit user request.
- Read operations may proceed when they directly answer the user's request.
- Before a write operation, summarize the intended mutation and request confirmation unless the user explicitly requested that exact mutation in the current turn.
- Never invent record IDs, customer data, pipeline stages, order IDs, or product identifiers.
- Search first when the target record is ambiguous.
- Never retry a failed write blindly.
- Surface server validation and permission errors clearly.
- Do not expose access tokens, OAuth data, or internal identifiers unnecessarily.
- The plugin does not charge cards, transfer money, issue refunds, or execute financial transactions.
- Use only tools actually exposed by the connected MCP server.
- Do not claim successful completion until the MCP tool returns a successful result.
- After a successful write, report the affected workspace and record.
