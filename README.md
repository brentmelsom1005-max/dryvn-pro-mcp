# Dryvn Pro MCP

[![Listed on Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/) [![Listed on HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com) [![Featured on TrustedMCP](https://trustedmcp.io/badge/s/fxsjmuubok7czwqllsvg.svg)](https://trustedmcp.io/l/fxsjmuubok7czwqllsvg) · [ToolIndex](https://toolindex.org/) · [Glama connector](https://glama.ai/mcp/connectors/io.github.brentmelsom1005-max/dryvn-pro)

Connect an AI assistant to your Dryvn Pro workspace to check jobs, estimates, crew tasks and invoices for a trades business.

## Connect

1. Use an existing [Dryvn Pro account](https://www.mydryvnpro.com/). Learn about the service at [Dryvn AI](https://dryvn.ca/).
2. In a client that supports remote MCP over Streamable HTTP and OAuth, add **Dryvn Pro** with this server URL:

   `https://api.dryvn.ca/mcp`

3. Sign in with Dryvn, check the workspace and requested permissions, and authorize only the access you need. A direct browser request without authorization returns HTTP 401.
4. Start with a read-only question. Review the response against your records before taking action.

## Try these questions

- Which jobs are on my list?
- Show my estimates and flag the ones that need follow-up.
- Which invoices are outstanding?
- What tasks do I have open?

The connector also exposes tools to prepare quotes, tasks, schedule changes and follow-ups. Some tools can change records. Review the details and required approvals before confirming any change.

## Data and permissions

This is a hosted service from Dryvn AI Inc. Access requires a Dryvn account. Your AI client may receive business records returned by the tools you use. Only connect a client approved for your business data. Never post access tokens, private job details or customer information in public issues.

This repository contains public connection metadata and documentation only. It does not contain the hosted application source or any business records.

For connection help, contact [Dryvn AI](https://dryvn.ca/).

