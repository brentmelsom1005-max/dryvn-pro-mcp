# Dryvn Pro MCP

[![Listed on Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/) [![Listed on HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com) [![Featured on TrustedMCP](https://trustedmcp.io/badge/s/fxsjmuubok7czwqllsvg.svg)](https://trustedmcp.io/l/fxsjmuubok7czwqllsvg) · [ToolIndex](https://toolindex.org/) · [Glama connector](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro)

Connect an AI assistant to your Dryvn Pro workspace to check jobs, estimates, crew tasks and invoices for a trades business.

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

Seeing `MCP_AUTH_REQUIRED` in a browser? Paste the address into your assistant’s connector settings.

**Already started signup from your assistant?** Keep the original Dryvn tab open. If your verification email opens another tab, finish signup and return to the original tab to review access. If you see only **Connected apps** or the request expires, start the connection again from your assistant and sign in with the same account. You don’t need another workspace.

## Create your first invoice

Add a job in Dryvn Pro or choose an existing one. In **Invoices**, select **New invoice**, choose the job, enter the work and prices, then select **Create invoice**. Check the draft before sending it.

If your assistant offers invoice drafting, you can also ask it to prepare a draft for a specific job. The owner must approve the request in Dryvn. Check pending approvals and existing drafts before retrying. Saving a draft does not send it to the customer.

## Continue after your trial

The workspace owner can open **Billing** in Dryvn Pro to review the price, billing period and first charge date before subscribing. Check your subscription status in Billing after checkout. If the status is unclear, check for a receipt before trying again.

## Try these questions

- Which jobs are on my list?
- Show my estimates and flag the ones that need follow-up.
- Which invoices are outstanding?
- What tasks do I have open?

The connector also exposes tools to prepare quotes, tasks, schedule changes and follow-ups. Some tools can change records. Review the details and required approvals before confirming any change.

## Data and permissions

This is a hosted service from Dryvn AI Inc. Access requires a Dryvn account. Your AI client may receive business records returned by the tools you use. Only connect a client approved for your business data. Never post access tokens, private job details or customer information in public issues.

This repository contains public connection metadata and documentation only. It does not contain the hosted application source or any business records.

## Need help connecting?

If a request fails, try one question at a time. If you asked Dryvn to save a change, check the workspace before retrying so you do not create it twice.

[Email Dryvn support](mailto:support@dryvn.ca?subject=Dryvn%20Pro%20MCP%20connection%20help) or visit [Contact Dryvn](https://www.dryvn.ca/contact). Tell us which assistant you used, what step failed, the approximate time and time zone, and any error text with private details removed. Never include passwords, sign-in links, authorization codes, customer records or payment details.

