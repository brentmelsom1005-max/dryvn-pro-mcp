<img src="https://dryvn.ca/__l5e/assets-v1/38c120d2-2ee6-45a8-b28a-3639ae85c0fc/dryvn-avatar-512-white.png" width="82" height="82" alt="Dryvn AI">

# Dryvn Pro — AI Business Management Software for Trades, Contractors & Small Businesses

Stop losing money on forgotten extras, missed follow-ups and work that never made it onto an invoice.

Dryvn Pro brings customers, estimates, jobs, crew scheduling, invoicing and business operations together in one place.

Connect your AI assistant through MCP and manage your business through everyday conversation.

Built for contractors, tradespeople and small business owners who want their evenings and weekends back.

**Try Dryvn Pro free for 30 days. No credit card required.**

[Dryvn.ca](https://www.dryvn.ca/)

## Connect your AI assistant through MCP

Before you leave the job site, ask *“Which estimates still need a follow-up?”* Pick one and ask for a draft message. You can review the wording before you contact the customer.

[Start your free trial](https://www.mydryvnpro.com/signup) · [Sign in](https://www.mydryvnpro.com/) · [Watch the 9-second mobile demo](https://www.dryvn.ca/__l5e/assets-v1/17f9af75-d19e-49e3-b1c0-d9b53703099b/pro-dashboard-sample-workspace.mp4) · [Get help](https://www.dryvn.ca/contact)

[![Dryvn Pro sample workspace with active jobs and estimates](https://www.dryvn.ca/__l5e/assets-v1/fc76f5ab-5c24-4e46-90fa-2a328eca3321/dashboard-overview.webp)](https://www.dryvn.ca/__l5e/assets-v1/17f9af75-d19e-49e3-b1c0-d9b53703099b/pro-dashboard-sample-workspace.mp4)

*Dryvn Pro sample workspace. Your assistant uses its own chat interface.*

## What to ask on a workday

| When | Try this |
| --- | --- |
| Before dispatch | What jobs are scheduled today and which crew tasks are still open? |
| After a site visit | Find the estimate for the gate repair. Draft a follow-up I can review. |
| Before invoicing | List completed jobs and the invoices you can match to them. Flag anything uncertain. |
| At the end of the week | Which invoices have an outstanding balance? Group them by customer. |

## Connect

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

**Can read records but can’t save a change?** Check your role and the access you granted. If your assistant requested only read access, reconnect with write access only when you need it. Workspace approval rules still apply.

Seeing `MCP_AUTH_REQUIRED` in a browser? Paste the address into your assistant’s connector settings.

**Already started signup from your assistant?** Keep the original Dryvn tab open. If your verification email opens another tab, finish signup and return to the original tab to review access. If you see only **Connected apps** or the request expires, start the connection again from your assistant and sign in with the same account. You don’t need another workspace.

## Contractor workflows for Dryvn Pro MCP

[Connect your assistant](#connect) and confirm the business name before you start. For these examples, use read access and ask for the answer in chat. Keep changes and customer messages for your own review.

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

## Directory links

[![Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/) [![HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com) [![TrustedMCP](https://trustedmcp.io/badge/s/fxsjmuubok7czwqllsvg.svg)](https://trustedmcp.io/l/fxsjmuubok7czwqllsvg) · [ToolIndex](https://toolindex.org/) · [Glama connector](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro) · [AllMCPs](https://allmcps.com/mcp/dryvn-pro)
