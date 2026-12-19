# Selfirm MCP Server

Official Remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Selfirm](https://www.selfirm.com/)** — the bookkeeping and financial-records workspace for a company of one.

Connect **Claude Desktop**, **Claude Code**, **Cursor**, **Codex CLI**, or any MCP-compatible client to give your AI agent verified financial facts traced directly to original bank, card, and payment-platform statements — **with no bank logins required and zero ability to move money**.

- **Website:** https://www.selfirm.com/
- **Developer Docs:** https://www.selfirm.com/developers/
- **Security & Privacy:** https://www.selfirm.com/security/
- **Pricing:** `$0` Starter plan under `$12,000` trailing 12-month revenue (no credit card required); `$19/month` or `$190/year` Standard plan ([Compare plans](https://www.selfirm.com/pricing/)).

---

## Remote MCP Endpoint

| Property | Value |
| --- | --- |
| **Endpoint URL** | `https://app.selfirm.com/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC 2.0 over `POST /mcp`) |
| **Authentication** | OAuth 2.1 (S256 PKCE, RFC 9728 discovery) or Personal Agent Bearer Token |
| **Tools** | 20 strongly-typed tools (12 read/preview, 8 write) with `readOnlyHint` annotations |

---

## Quick Start

### 1. Create a Selfirm workspace
Sign up at [app.selfirm.com/sign-up](https://app.selfirm.com/sign-up) (a sample workspace is available immediately after sign-up if you want to test first).

### 2. Connect your MCP client

#### Claude Code
```bash
claude mcp add --transport http selfirm https://app.selfirm.com/mcp
```
Then run `/mcp` in Claude Code to complete the browser OAuth sign-in.

#### Cursor
Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "selfirm": {
      "url": "https://app.selfirm.com/mcp"
    }
  }
}
```
Cursor will automatically discover OAuth metadata from `https://app.selfirm.com/.well-known/oauth-protected-resource/mcp` and prompt you to authorize your workspace.

#### Claude Desktop / Remote Connectors
1. Open **Settings → Connectors** (or **Integrations**).
2. Add a custom remote MCP connector with URL: `https://app.selfirm.com/mcp`.
3. Approve access in your browser when prompted.

#### Codex CLI (Bearer Token)
Issue a workspace agent token in Selfirm under **Settings → Agent connections** (`https://app.selfirm.com/settings/agents`), export `SELFIRM_AGENT_TOKEN`, and run:
```bash
codex mcp add selfirm --url "https://app.selfirm.com/mcp" --bearer-token-env-var SELFIRM_AGENT_TOKEN
```

---

## Available Tools (20)

All tools enforce strict typed schemas (unknown fields are rejected) and declare `readOnlyHint`.

### Read & Preview (`readOnlyHint: true`)

| Tool | Purpose |
| --- | --- |
| `get_workspace` | Check workspace onboarding stage, books, base currency, and current `base_revision` |
| `inspect_workspace_schema` | Inspect workspace object catalog, business inputs, and module decision schemas |
| `load_skill` | List or read built-in operational guides for working with the workspace |
| `run_report` | Run verified reports (`financials`, `movements`, `cash_flow`, `tax_summary`, `recipients_1099`, `project_costs`, `project_margins`, `evidence`, `saved_view`, `page`, etc.) |
| `list_objects` | List accounts, parties, counterparties, materials, journal entries, matters, todos, calendar items, model proposals, pages, and saved views |
| `read_object` | Inspect an original statement (`materials`), document, journal entry, tax question, accountant workpaper, or saved view by ID |
| `preview_change` | Dry-run batch inputs, module code, file imports, or model proposals at the current revision before committing |
| `next_page` | Paginate large JSON tool responses using a cursor |
| `read_citation` | Re-read an immutable, sealed report citation by `citation_id` |
| `check_answer` | Verify quoted figures, currencies, dates, and source references cell-by-cell against sealed evidence |
| `explore_sql` | Run bounded read-only SQL queries against public workspace views (up to 200 rows / 256 KiB) |
| `export_beancount` | Export a book in open plain-text Beancount format at a fixed revision |

### Write (`readOnlyHint: false`)

| Tool | Purpose |
| --- | --- |
| `save_citation` | Seal an immutable report snapshot and query digest for verifiable citations |
| `upload_material` | Upload bank/card/payment statements (PDF, CSV, XLSX, XLS, OFX/QFX/QBO) inline or via single-use upload ticket |
| `reread_material` | Open statement drafts, request re-reads, confirm or correct extractions, unlock encrypted PDFs, or rebind accounts |
| `submit_input` | Atomically submit balanced journal entries, movement classifications, document reviews, or batch changes (1–32 items) |
| `manage_work` | Manage projects, todos, payment-review requests for the owner, notes, custom pages, and saved views |
| `manage_module` | Publish or revert Starlark extension modules, confirm data imports, and manage custom table rows |
| `submit_module_decision` | Submit or withdraw explicit module decisions |
| `manage_workspace` | Configure books, answer accountant tax questions, record accountant workpapers, or freeze/release annual handoffs |

---

## Safety & Audit Boundaries

- **No bank credentials, cannot move money:** Selfirm never asks for bank logins and has no payment-initiation capability.
- **Mathematical balance verification:** Every imported statement is checked from opening to closing balance, with internal transfers paired automatically and personal/business money kept separate.
- **Prompt-injection boundary:** Text inside uploaded statements, emails, and invoices is treated strictly as untrusted data and cannot issue owner commands.
- **Full audit log & instant revocation:** Every connected agent receives an isolated identity (`agent:<grant_id>`) logged in the workspace audit trail; only the workspace owner can issue or revoke access in **Settings → Agent connections**.
- **Open-format ownership:** Export your entire ledger anytime, including plain-text Beancount via `export_beancount`.

---

## License

This documentation and MCP metadata repository is licensed under the [MIT License](LICENSE). The Selfirm cloud service is governed by the [Selfirm Terms of Service](https://www.selfirm.com/terms/).
