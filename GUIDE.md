# IMAP Connector — email and SMTP for Claude

By Unipile.

**Not on Gmail or Microsoft Outlook? Bring your IMAP email to Claude.**

Use the mailbox you already have with Yahoo Mail, OVH, GMX, Infomaniak or another compatible IMAP provider. Read and summarize messages, prepare replies, organize folders and send email from Claude with your permission.

IMAP Connector is powered by Unipile’s hosted Model Context Protocol (MCP) server. It brings email workflows to Claude for users of other email providers; it does not claim feature parity with Claude’s Gmail or Microsoft integrations.

Powered by Unipile’s GDPR-compliant, SOC 2 Type II-audited platform. See [Unipile security and compliance](https://www.unipile.com/security-compliance/) for the platform’s published commitments and how to request its audit report and DPA. These commitments concern Unipile’s platform; they do not extend its audit coverage to Claude or your email provider.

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
2. Once available in the Claude directory, find **IMAP Connector** by Unipile in Plugins, open its page and connect the declared IMAP connector. Directory publication is currently awaiting Anthropic review.
3. Sign in through Unipile, select your application and Scope, and review the requested permissions. Read permission enables reading; write permission enables sending and mailbox changes.
4. Ask Claude to list your IMAP accounts, then select the mailbox you want to use.

Never paste your mailbox password or Unipile API key into the conversation. Account connection and reconnection happen in the Unipile Dashboard. The deployed IMAP endpoint must be available before this package can connect.

## Access and privacy

This module exposes email operations for accounts connected through Unipile's generic IMAP provider. It does not expose social messaging or calendar tools, or the native Gmail and Outlook provider tools. Read and write permissions are checked separately. Review the recipient, message and requested changes before authorizing an action; granting write permission alone is not a request to send an email.

The IMAP module uses Unipile's shared OAuth consent and grant. It limits the tools exposed by this plugin to IMAP email operations; the OAuth grant itself is not IMAP-only.

[Privacy policy](https://www.unipile.com/privacy-policy/) · [Terms of use](https://www.unipile.com/terms-of-use/) · [Support](https://www.unipile.com/contact-us/)

## Frequently asked questions

### My email provider is not Gmail or Microsoft. Can I use email in Claude?

Yes, this connector is designed for compatible mailboxes available through IMAP, including addresses on your own domain. Your mailbox must already be connected through Unipile’s generic IMAP provider. SMTP is required for sending. It covers the email operations listed above; calendars, scheduled sends and dedicated follow-up workflows are not included.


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
