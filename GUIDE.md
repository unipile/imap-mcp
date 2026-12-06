# IMAP Connector — email and SMTP for Claude

By Unipile.

IMAP MCP is a hosted Model Context Protocol connector by Unipile for working with IMAP email in Claude. Read messages, summarize selected emails, draft replies, browse attachments and organize folders. Sending uses SMTP and requires write permission.

## What you can do

- Catch up on email: ask Claude to read and summarize a selected set of messages or an email thread.
- Prepare a reply: draft text for review, or save a draft in your mailbox when requested.
- Work with attachments: retrieve an attachment from an email you select.
- Organize your mailbox: browse folders, move messages and mark email as read or unread.
- Send email when you ask: sending uses the SMTP configuration of your connected account and requires write permission.

Examples to try:

- “Summarize the latest 10 emails in my INBOX and list the questions people asked me.”
- “Read this email thread and draft a reply here for me to review. Do not send it.”
- “Show me the attachments on this email.”
- “Mark these selected messages as read.”

Summaries and reply text are produced by Claude from the emails it retrieves. Mailbox permissions, provider limits and pagination determine what can be read; a summary of one page is not a complete mailbox audit.

## IMAP and SMTP providers

Using Yahoo Mail, OVH, GMX, Infomaniak or another IMAP provider? This module works with mailboxes connected through Unipile’s generic IMAP provider. Your plan and provider must permit IMAP access; SMTP must be configured separately for sending. Provider settings, app passwords and account restrictions vary. These names describe intended IMAP use cases, not certified integrations or completed provider-specific tests.

## Before connecting

You need a Unipile account, an IMAP mailbox already connected in Unipile, and access granted by your application's administrator. Your access is limited to the assigned application and Scope, which is the group of accounts you are authorized to use. Installing the plugin does not create an account or grant access to someone else's mailbox.

Ask your administrator about the Unipile subscription or access arrangements required for your application. This plugin does not include free email hosting or a standalone mailbox service.

## Connect in Claude

1. In Unipile, open `/my-mcp-accounts` on your Dashboard and connect your mailbox through the generic IMAP provider. Configure SMTP if you want to send email.
2. In the plugin's Connectors tab, connect **IMAP Connector by Unipile**. Alternatively, add a custom connector with `https://api.unipile.com/mcp/imap`.
3. Sign in through Unipile, select your application and Scope, and review the requested permissions. Read permission enables reading; write permission enables sending and mailbox changes.
4. Ask Claude to list your IMAP accounts, then select the mailbox you want to use.

Never paste your mailbox password or Unipile API key into the conversation. Account connection and reconnection happen in the Unipile Dashboard. The deployed IMAP endpoint must be available before this package can connect.

## Access and privacy

This module exposes email operations for accounts connected through Unipile's generic IMAP provider. It does not expose social messaging or calendar tools, or the native Gmail and Outlook provider tools. Read and write permissions are checked separately. Review the recipient, message and requested changes before authorizing an action; granting write permission alone is not a request to send an email.

The IMAP module shares Unipile's OAuth consent and grant with the full MCP endpoint. It limits the tools exposed at `/mcp/imap`; it does not create an IMAP-only OAuth grant. The full MCP can still be added manually as a separate custom connector at `https://api.unipile.com/mcp`.

[Privacy policy](https://www.unipile.com/privacy-policy/) · [Terms of use](https://www.unipile.com/terms-of-use/) · [Support](https://www.unipile.com/contact-us/)

## Frequently asked questions

### What is an IMAP MCP server?

An IMAP MCP server exposes mailbox operations to an AI assistant through Model Context Protocol. This package connects to Unipile’s hosted endpoint; it does not run an IMAP server locally or provide email hosting.

### Does IMAP MCP work with Yahoo Mail, OVH, GMX or Infomaniak?

These are examples of IMAP mailbox use cases. A mailbox must support IMAP access under its provider’s settings and be connected through Unipile’s generic IMAP provider. Provider-specific availability and authentication restrictions apply; these examples are not certifications or claims of completed provider-specific testing.

### Can I send email with MCP?

Yes, when the connected mailbox has SMTP configured, the user grants write permission and requests the send. IMAP handles mailbox access; SMTP handles sending. Review recipients and content before sending.

### Is this a free, standalone or local email server?

No. This public repository distributes the connector configuration and guide. It requires the hosted Unipile service, a Unipile account, a connected mailbox and administrator-granted access. Subscription requirements depend on your application.

### Which AI tools can use it?

This distribution is prepared for Claude. The remote endpoint uses Streamable HTTP and OAuth; compatibility with other MCP clients must be verified individually. A public repository or catalogue scan is not evidence that a specific client’s sign-in flow has passed.

### Does it retain data sent through MCP?

There is no dedicated storage of data sent through MCP. Account synchronization may retain technical data. For the Claude submission, Unipile declares retention of data received from Claude as under 30 days. Connected-account credentials and other service records follow the linked privacy policy; this duration is not a blanket retention period for every Unipile record.
