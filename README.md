# Dryvn Pro MCP

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.brentmelsom1005--max%2Fdryvn--pro-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.brentmelsom1005-max%2Fdryvn-pro) [![Dryvn Pro MCP connector](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro) [![30-day free trial](https://img.shields.io/badge/Free%20trial-30%20days%2C%20no%20card-2ea44f)](https://www.mydryvnpro.com/signup) [![TrustedMCP](https://trustedmcp.io/badge/s/fxsjmuubok7czwqllsvg.svg)](https://trustedmcp.io/l/fxsjmuubok7czwqllsvg)

Dryvn Pro lets trades contractors use AI agents to check jobs, spot unpaid invoices and draft customer follow-ups from their business records.

[Watch ChatGPT check jobs and inventory](https://www.youtube.com/shorts/sGPKJAwpkXM) · [More Shorts](https://www.youtube.com/@MyDryvnAi/shorts) · [Quick start](#quick-start) · [Tool reference](#tool-reference) · [Start a trial](https://www.mydryvnpro.com/signup)

**Try one question before you leave the site.** “Compare the fence estimate with the invoice. Is the $425 gate on both? Show the matching lines and flag anything you can’t verify. Don’t change anything.”

If this helped you catch an extra, [open the repository](https://github.com/brentmelsom1005-max/dryvn-pro-mcp) and select **Star** to find it again.

<!-- Demo GIF brief: docs/gate-check.gif, 10–12 s, 960×540, <= 4 MB. Use a fictional workspace. Show the question, matching estimate line, then missing invoice line and review prompt. No names, credentials or live sends. Add alt text and link the recording only after review. -->

## Quick connect

Dryvn Pro is business management software for trades. Its MCP server is hosted, so there is nothing to install.

- Server URL: `https://api.dryvn.ca/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth with your Dryvn Pro account

Claude Code:

```sh
claude mcp add --transport http dryvn-pro https://api.dryvn.ca/mcp
```

Then open `/mcp`, choose Dryvn Pro and sign in. For ChatGPT, see the steps at [dryvn.ca/connect](https://www.dryvn.ca/connect). Claude Desktop, Cursor, VS Code and Codex setups are under [Quick start](#quick-start) below.

New to Dryvn Pro? [Start a free 30-day trial](https://www.mydryvnpro.com/signup). No card is required.

If this repo is useful, star it at the top of the page so other contractors and developers can find it.

## Connect your AI assistant through MCP

Before you leave the job site, ask *“Which estimates still need a follow-up?”* Pick one and ask for a draft message. You can review the wording before you contact the customer.

[Start a 30-day trial](https://www.mydryvnpro.com/signup) · [Sign in](https://www.mydryvnpro.com/) · [Get help](https://www.dryvn.ca/contact) · [ToolIndex](https://toolindex.org/)

![Ask Dryvn finding estimates that need a follow-up and drafting an unsent message](docs/images/ask-chat.png)

*Sample workspace with made-up data. This is Ask inside Dryvn Pro; your own AI uses its own chat.*

## What Dryvn is

Talk to Dryvn. It handles more of the routine work around your business and brings you in when your decision is actually needed. Dryvn Pro is the plan for job-based businesses: jobs, estimates, invoices, schedule and crew in one place, with a chat that does the work.

Ask in plain words: who owes you money, what's on tomorrow, which estimates need a follow-up. Dryvn answers from your own records and drafts the next step. Nothing goes to a customer until you approve it.

Already use Claude or ChatGPT? Connect it to Dryvn Pro. Your AI reads the same jobs and invoices you see in the dashboard, and it only gets the access you give it.

| Home: today's decisions wait for your yes | On a phone |
|---|---|
| ![Dryvn Pro home with two decisions waiting for Approve or Decline](docs/images/home.png) | ![Ask Dryvn on a phone](docs/images/phone.png) |

### What's new

- One continuous Ask chat. Ask, follow up and keep going in one conversation. Recents can be renamed, archived, deleted with a way back, and sorted into your own folders.
- A setup kit for your own AI: a guided setup interview, Import for your customer list, and the rules your AI follows.
- Connect your own AI from Settings in Dryvn Pro.
<!-- WHATSNEW-TOOLS: add the next line only once the API release with the clearer tool wording is live:
- Clearer tool descriptions, so your AI picks the right tool first.
-->

Price: see [dryvn.ca/pricing](https://www.dryvn.ca/pricing), or Billing inside Dryvn Pro.

## Quick start

Dryvn Pro runs online. You do not need to download a ZIP or install software from this repository.

**New to Dryvn Pro?** [Start a free 30-day trial](https://www.mydryvnpro.com/signup). No card is required. Finish email and phone verification and set up your business before connecting. If you already have a workspace, [sign in](https://www.mydryvnpro.com/) with that account.

1. In your AI assistant, add a remote MCP server named **Dryvn Pro**. Your assistant must support Streamable HTTP and OAuth.
2. Copy this address into the server URL field.

   ```text
   https://api.dryvn.ca/mcp
   ```

3. Sign in with Dryvn, check the workspace and requested permissions, and authorize only the access you need.
4. Ask **“Which jobs are on my list?”** A successful response with no jobs is normal for a new workspace.

**Using Claude Code?** Run this command in the project where you want to use Dryvn, then open `/mcp` and choose Dryvn Pro to sign in.

```sh
claude mcp add --transport http dryvn-pro https://api.dryvn.ca/mcp
```

### Client configuration

Merge the relevant entry into your existing configuration. Keep credentials out of the file. Restart or refresh the client, select Dryvn Pro and complete OAuth in the browser.

**Claude Desktop** · `claude_desktop_config.json` for the optional bridge. Prefer Settings → Connectors → Add custom connector. Enter the HTTPS address above. For a desktop setup that only accepts local commands, the optional JSON below launches the third-party [mcp-remote bridge](https://github.com/geelen/mcp-remote) with Node.js. Review and approve the package before running it. Use one method.

```json
{
  "mcpServers": {
    "dryvn-pro": {
      "command": "npx",
      "args": ["mcp-remote", "https://api.dryvn.ca/mcp"]
    }
  }
}
```

**Cursor** · `.cursor/mcp.json`

```json
{
  "mcpServers": {
    "dryvn-pro": { "url": "https://api.dryvn.ca/mcp" }
  }
}
```

**VS Code** · `.vscode/mcp.json`

```json
{
  "servers": {
    "dryvn-pro": { "type": "http", "url": "https://api.dryvn.ca/mcp" }
  }
}
```

**OpenAI Codex** · `~/.codex/config.toml`

```toml
[mcp_servers.dryvn-pro]
url = "https://api.dryvn.ca/mcp"
```

```sh
codex mcp login dryvn-pro
```

### OAuth and troubleshooting

Start with read access. Check the selected business before consenting. Read access covers lookups and eligible previews. Saving a draft is a write. Decline write access unless your workflow needs it.

| Symptom | Next step |
| --- | --- |
| 401 or sign-in expired | Use the client’s reconnect flow. Finish the browser prompt and return to the client. |
| Connected, but missing tools | Check workspace, permissions and enabled features. Refresh the tool list. |
| Request held for approval | Open Dryvn to review the original request. Do not resubmit it. |
| Unclear whether a change succeeded | Check the original record and approval status before retrying. Never paste credentials into an issue. |

**Already started signup from your assistant?** Keep the original Dryvn tab open. If your verification email opens another tab, finish signup and return to the original tab to review access. If you see only **Connected apps** or the request expires, start the connection again from your assistant and sign in with the same account. You don’t need another workspace.

## Contractor workflows for Dryvn Pro MCP

[Connect your assistant](#quick-start) and confirm the business name before you start. For these examples, use read access and ask for the answer in chat. Keep changes and customer messages for your own review.

### Check overdue invoices after a partial payment

A customer owes $825. How much should you follow up on today? Check the due dates before asking for the full balance.

> Show unpaid invoices by customer. Include the invoice number, due date, payments and remaining balance. Separate overdue amounts from balances still within terms. Flag missing dates or incomplete payment records. Don’t change anything or send reminders.

Here’s a fictional example as of December 20. All amounts are in Canadian dollars.

| Invoice | Due | Billed | Paid | Remaining | Follow up today |
| --- | --- | ---: | ---: | ---: | --- |
| F-101 | Dec 10 | $1,200 | $800 | $400 | Yes |
| F-102 | Dec 29 | $425 | $0 | $425 | No |
| F-103 | Dec 15 | $750 | $750 | $0 | No |

**$400 is overdue.** The other $425 is still within terms. Check the latest payment records before contacting the customer.

> Write a short reminder here in chat for F-101 only. Mention the $800 payment and the $400 balance. Don’t save or send it.

### Six more questions for the field and office

| Task | Ask your assistant |
| --- | --- |
| Business management | Which active jobs, outstanding estimates and unpaid invoices need my attention today? Show the record behind each item. |
| CRM and sales | Find the gate repair estimate. Draft a follow-up asking whether the customer wants to go ahead. Leave it in chat. |
| Project management | Group open tasks by job. Flag tasks with no assigned crew member or due date. |
| Crew scheduling | Show tomorrow’s jobs in time order. Flag overlapping crew assignments and missing start times. |
| Workflow automation | Turn today’s open tasks into a handoff checklist grouped by crew. Show it here without changing the schedule. |
| Construction and field service | Compare the fence job’s estimate and invoice line items. Is the gate listed on both? If the records don’t establish a match, show what I need to check. |

If a field is unavailable, ask the assistant to mark it unknown. Check the job file before treating a missing line as unbilled work.

### Feedback for developers

**Did the invoice example help you catch a payment mistake?** We’re working toward our first 100 GitHub stars. If you found the guide useful, click **Star** at the top of this repository to save it and help other developers find it.

Building an MCP client? Try the three fictional invoices above in a test workspace. Does your client keep the $425 out of the overdue total? [Tell us where the setup or calculation was unclear](mailto:support@dryvn.ca?subject=Dryvn%20MCP%20invoice%20example). Include the client name and a redacted result. Leave out customer data and sign-in details.

[Dryvn Pro on MCP Toplist](https://mcptoplist.com/server/io.github.brentmelsom1005-max%2Fdryvn-pro)

## Create your first invoice

Add a job in Dryvn Pro or choose an existing one. In **Invoices**, select **New invoice**, choose the job, enter the work and prices, then select **Create invoice**. Check the draft before sending it.

If your assistant offers invoice drafting, you can also ask it to prepare a draft for a specific job. The owner must approve the request in Dryvn. Check pending approvals and existing drafts before retrying. Saving a draft does not send it to the customer.

## Continue after your trial

The workspace owner can open [Billing](https://www.mydryvnpro.com/billing) in Dryvn Pro to review the price, billing period and first charge date before subscribing. Check your subscription status in Billing after checkout. If the status is unclear, check for a receipt before trying again.

The connector also exposes tools to prepare quotes, tasks, schedule changes and follow-ups. Some tools can change records. Review the details and required approvals before confirming any change.

## Data and permissions

This is a hosted service from Dryvn AI Inc. Access requires a Dryvn account. Your AI client may receive business records returned by the tools you use. Only connect a client approved for your business data. Never post access tokens, private job details or customer information in public issues.

This repository contains public connection metadata and documentation only. It does not contain the hosted application source or any business records.

## Need help connecting?

If a request fails, try one question at a time. If you asked Dryvn to save a change, check the workspace before retrying so you do not create it twice.

[Email Dryvn support](mailto:support@dryvn.ca?subject=Dryvn%20Pro%20MCP%20connection%20help) or visit [Contact Dryvn](https://www.dryvn.ca/contact). Tell us which assistant you used, what step failed, the approximate time and time zone, and any error text with private details removed. Never include passwords, sign-in links, authorization codes, customer records or payment details.


[Privacy](https://www.dryvn.ca/privacy) · [Terms](https://www.dryvn.ca/terms) · [Dryvn AI Inc.](https://dryvn.ca/)

## Tool reference

The connector groups many actions into a shorter list of tools, where a `kind` input picks the action. The reference below is a snapshot of the individual actions under their own names. Your client gets the subset enabled for your business, role and OAuth grant. Use `tools/list` for the current set.

[Exact schemas and descriptions](docs/tools.json) · [Authority map](docs/authority.json)

The compact JSON is 151,482 bytes in UTF-8. Client context use depends on how the client loads tools. Start with the group you need. For large result sets, ask for one page, date range or job at a time.

The tables use titles from the reference manifest. All reads and previews carry `readOnlyHint: true`. All writes carry `readOnlyHint: false`. **External** marks `openWorldHint` and **Destructive** marks `destructiveHint`. Other rows have both flags false. All 95 declare `idempotentHint: true`. Reuse the same request key where required. Check the outcome before retrying. The server enforces permissions independently of these hints.

<details>
<summary>Read-only</summary>

Look up records or status in the connected business.

| Tool | Purpose | Flags |
| --- | --- | --- |
| `dryvn_get_calendar_connection` | Calendar connection health | — |
| `dryvn_get_financial_summary` | Financial summary | — |
| `dryvn_list_jobs` | List jobs | — |
| `dryvn_list_invoices` | List invoices | — |
| `dryvn_list_estimates` | List estimates | — |
| `dryvn_list_customers` | List customers | — |
| `dryvn_get_invoice` | Read an invoice | — |
| `dryvn_get_quote` | Read a quote or estimate | — |
| `dryvn_get_customer` | Read a customer | — |
| `dryvn_get_job` | Read a job | — |
| `dryvn_get_crew_state` | Read crew state | — |
| `dryvn_get_time_summary` | Read recent time entries | — |
| `dryvn_get_schedule` | Read schedule | — |
| `dryvn_get_deal` | Read a deal | — |
| `dryvn_get_lead` | Read a lead or inquiry | — |
| `dryvn_get_profile` | Connected user and organizations | — |
| `dryvn_get_financial_attention` | Overdue receivables needing attention | — |
| `dryvn_get_open_obligations` | Open obligations and breached deadlines | — |
| `dryvn_get_open_journeys` | Active follow-through journeys | — |
| `dryvn_get_business_state` | Business operating pulse | — |
| `dryvn_search_records` | Search business records | — |
| `dryvn_get_task` | Read a business task | — |
| `dryvn_list_tasks` | List business tasks | — |
| `dryvn_get_cash_position` | Cash position | — |
| `dryvn_get_payroll_obligations` | Payroll obligations | — |
| `dryvn_get_payables` | Payables and recurring expenses | — |
| `dryvn_get_inventory_reorder` | Inventory items at or below reorder level | — |
| `dryvn_list_knowledge` | List knowledge base notes | — |
| `dryvn_get_knowledge` | Read one knowledge base note | — |
| `dryvn_list_playbooks` | List playbooks | — |
| `dryvn_get_playbook` | Read one playbook | — |
| `dryvn_list_vendors` | List vendors | — |
| `dryvn_list_takeoffs` | List blueprint takeoffs | — |
| `dryvn_get_takeoff` | Read one blueprint takeoff | — |
| `dryvn_search_documents` | Search stored document readings | — |
| `dryvn_list_capabilities` | List what this connection can do | — |
| `dryvn_search_knowledge_records` | Search company knowledge records | — |
| `dryvn_get_knowledge_record` | Read one company knowledge record with its history | — |
| `dryvn_get_business_terminology` | Read this business's own names for things | — |
| `dryvn_get_operational_stages` | Read the fixed job statuses and journey stages | — |
| `dryvn_get_capability_configuration` | Read this business's capability configuration | — |
| `dryvn_get_notification_preferences` | Read this business's notification preferences | — |
| `dryvn_list_supplier_prices` | List current supplier prices | — |
| `dryvn_get_supplier_price_history` | Read the price history of one supplier SKU | — |
| `dryvn_get_estimate_vs_actual` | Compare a job's estimate with its recorded costs | — |
| `dryvn_list_expenses` | List expenses | — |
| `dryvn_list_payments` | List payments received | — |
| `dryvn_get_customer_history` | Read a customer's work and invoice history | — |
| `dryvn_list_job_crew` | List the crew assigned to a job | — |
| `dryvn_get_safety_summary` | Read the safety summary | — |
| `dryvn_list_site_inspections` | List site inspections | — |
| `dryvn_list_corrective_actions` | List safety corrective actions | — |
| `dryvn_list_deals` | List deals in the pipeline | — |
| `dryvn_get_setup_kit` | Read the Dryvn setup kit | — |
| `dryvn_get_setup_questions` | Read Dryvn's setup questions and which are answered | — |

</details>

<details>
<summary>Proposal / draft</summary>

Prepare a preview. A separate save or send step may be required.

| Tool | Purpose | Flags |
| --- | --- | --- |
| `dryvn_prepare_task` | Prepare a to-do task | — |
| `dryvn_prepare_customer_update` | Prepare a customer update | — |
| `dryvn_prepare_followup_plan` | Prepare a follow-up plan | — |
| `dryvn_prepare_quote` | Prepare a quote | — |
| `dryvn_prepare_schedule_change` | Prepare an appointment move | — |
| `dryvn_prepare_cash_scenario` | Prepare a cash scenario | — |
| `dryvn_prepare_knowledge_record` | Check a knowledge record before saving it | — |
| `dryvn_prepare_supplier_prices` | Check a supplier price list before saving it | — |
| `dryvn_prepare_estimate` | Prepare an estimate from a saved methodology | — |
| `dryvn_prepare_purchase_order` | Prepare draft purchase orders | — |
| `dryvn_prepare_business_setup` | Check setup answers before sending them | — |

</details>

<details>
<summary>Mutating / destructive</summary>

Can persist changes or initiate an action. Review the target, amount and required approvals.

| Tool | Purpose | Flags |
| --- | --- | --- |
| `dryvn_create_task` | Create a to-do task | — |
| `dryvn_update_task` | Update a business task | — |
| `dryvn_transition_task` | Change a business task status | Destructive |
| `dryvn_create_quote` | Create a draft quote | — |
| `dryvn_create_obligation` | Create a deadline obligation | External |
| `dryvn_create_conversation_obligations` | Create deadline obligations from a conversation | — |
| `dryvn_create_followup` | Schedule a personal follow-up reminder | External |
| `dryvn_save_knowledge_record` | Propose a company knowledge record | — |
| `dryvn_approve_knowledge_record` | Approve a company knowledge record (owner authority) | — |
| `dryvn_retire_knowledge_record` | Retire a company knowledge record (owner authority) | — |
| `dryvn_save_supplier_prices` | Propose supplier prices | — |
| `dryvn_approve_supplier_prices` | Approve supplier prices (owner authority) | — |
| `dryvn_create_purchase_order_draft` | Save a draft purchase order | — |
| `dryvn_create_customer` | Add a customer record | — |
| `dryvn_create_job` | Create a job for a customer | — |
| `dryvn_create_invoice_draft` | Save a DRAFT invoice for a job | — |
| `dryvn_record_expense` | Record an expense the business paid | — |
| `dryvn_prepare_import` | Send customers to Dryvn's import review | — |
| `dryvn_create_lead` | Create a lead | — |
| `dryvn_change_lead_stage` | Change a lead stage | — |
| `dryvn_log_crew_time` | Log crew time to a job | — |
| `dryvn_create_change_order` | Create a proposed change order | — |
| `dryvn_revise_quote` | Revise a quote | — |
| `dryvn_apply_schedule_change` | Apply a prepared appointment move | External |
| `dryvn_send_approved_quote` | Send an approved quote | External |
| `dryvn_send_approved_customer_update` | Send an approved customer update | External |
| `dryvn_request_change_order_approval` | Ask a customer to approve a change order | External |
| `dryvn_record_change_order_decision` | Record a customer's change-order decision (owner authority) | Destructive |
| `dryvn_submit_business_setup` | Send the setup answers to Dryvn for the owner to approve | — |

</details>

## Directory links

[![Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/) [![HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com) · [Glama connector](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro) · [AllMCPs](https://allmcps.com/mcp/dryvn-pro)
