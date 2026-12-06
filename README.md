# IMAP Connector by Unipile

Distribution package for the hosted IMAP/SMTP MCP endpoint. Setup and supported workflows: [GUIDE.md](GUIDE.md).

The root `.mcp.json` binds the Claude plugin to `https://api.unipile.com/mcp/imap`. This repository contains distribution files only; the hosted backend enforces account scope, provider filtering and read/write permissions. Keep the guide and manifest aligned with the deployed service. The full MCP remains separately available through manual configuration.

Release status: prepared for validation. A public package does not establish backend deployment, successful Claude OAuth, or directory approval.
