# FedRAMP Docs MCP Server

Welcome to the FedRAMP Docs MCP Server wiki! This MCP server provides 20 tools for querying FedRAMP 20x Key Security Indicators (KSIs), NIST controls, and compliance documentation.

## Quick Links

- **[Quick Start](Quick-Start)** - Get running in 5 minutes
- **[Installation Options](Installation)** - npm, npx, Docker
- **[MCP Client Setup](MCP-Client-Setup)** - Claude Desktop, Cursor, VS Code
- **[Tool Reference](Tool-Reference)** - All 20 MCP tools
- **[Troubleshooting](Troubleshooting)** - Common issues

## What is This?

This is an unofficial, community MCP server that indexes the official [FedRAMP/docs](https://github.com/FedRAMP/docs) repository and provides structured access to:

- **Key Security Indicators (KSI)** - 80+ security requirements organized by theme
- **NIST Control Mappings** - How FedRAMP requirements map to NIST SP 800-53
- **Compliance Documentation** - Official guidance, definitions, and procedures
- **Full-text Search** - Search across all markdown documentation

## Features

- Auto-detects all 12 FRMR JSON document types
- Extracts KSI entries, control mappings, and Significant Change references
- Fast markdown search with snippets and line numbers
- Structured diffing between FRMR versions
- Automatic repository updates

## Resources

- [GitHub Repository](https://github.com/ethanolivertroy/fedramp-docs-mcp)
- [npm Package](https://www.npmjs.com/package/fedramp-docs-mcp)
- [Full Documentation](https://github.com/ethanolivertroy/fedramp-docs-mcp/tree/main/docs)

## Disclaimer

This is an unofficial, community project and is not affiliated with, endorsed by, or associated with FedRAMP or the U.S. federal government.
