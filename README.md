<img src="https://dryvn.ca/__l5e/assets-v1/38c120d2-2ee6-45a8-b28a-3639ae85c0fc/dryvn-avatar-512-white.png" width="82" height="82" alt="Dryvn AI">

# Dryvn Pro for MCP

**Ask your AI assistant about the jobs, estimates and invoices in your Dryvn Pro workspace.**

Before you leave the job site, ask *“Which estimates still need a follow-up?”* Pick one and ask for a draft message. You can review the wording before you contact the customer.

[Start a 30-day trial](https://www.mydryvnpro.com/signup) · [Sign in](https://www.mydryvnpro.com/) · [Watch the 9-second mobile demo](https://www.dryvn.ca/__l5e/assets-v1/17f9af75-d19e-49e3-b1c0-d9b53703099b/pro-dashboard-sample-workspace.mp4) · [Get help](https://www.dryvn.ca/contact) · [ToolIndex](https://toolindex.org/)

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

[![Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/) [![HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com) [![TrustedMCP](https://trustedmcp.io/badge/s/fxsjmuubok7czwqllsvg.svg)](https://trustedmcp.io/l/fxsjmuubok7czwqllsvg) · [Glama connector](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro) · [AllMCPs](https://allmcps.com/mcp/dryvn-pro)
