# Tool Reference

fedramp-docs-mcp provides 20 tools for querying FedRAMP documentation.

## Discovery Tools

| Tool | Description |
|------|-------------|
| `list_frmr_documents` | List available FRMR JSON documents |
| `health_check` | Verify server status and indexed file counts |
| `list_versions` | List detected FRMR versions |

## KSI Tools

| Tool | Description |
|------|-------------|
| `list_ksi` | List KSI entries with optional filters |
| `get_ksi` | Get a specific KSI by ID |
| `filter_by_impact` | Filter KSIs by impact level (low/moderate/high) |
| `get_theme_summary` | Get all KSIs for a theme |
| `get_evidence_examples` | Get suggested evidence for compliance |

### KSI Themes

| Code | Theme |
|------|-------|
| AFR | Audit and Forensics |
| CED | Cryptographic Enforcement of Data |
| CMT | Configuration Management |
| CNA | Continuous Assurance |
| IAM | Identity and Access Management |
| INR | Incident Response |
| MLA | Malware Analysis |
| PIY | Privacy |
| RPL | Resilience and Planning |
| SVC | Service Protection |
| TPR | Third-Party Risk |

## Control Mapping Tools

| Tool | Description |
|------|-------------|
| `list_controls` | List control mappings |
| `get_control_requirements` | Get FedRAMP requirements for a NIST control |
| `analyze_control_coverage` | Coverage report by control family |
| `grep_controls_in_markdown` | Find control references in docs |

## Document Tools

| Tool | Description |
|------|-------------|
| `get_frmr_document` | Get full FRMR document |
| `search_markdown` | Full-text search |
| `read_markdown` | Read a specific markdown file |
| `search_definitions` | Search FedRAMP definitions |
| `get_requirement_by_id` | Get any requirement by ID |
| `diff_frmr` | Compare two FRMR documents |
| `get_significant_change_guidance` | Significant change references |

## System Tools

| Tool | Description |
|------|-------------|
| `update_repository` | Force update FedRAMP docs |

## Example Prompts

**KSI Queries:**
```
"List all KSIs related to identity management"
"Show high-impact KSIs"
"Get a summary of the IAM theme"
```

**Control Queries:**
```
"What FedRAMP requirements map to AC-2?"
"Find all mentions of SC-13 in the docs"
"Analyze control coverage"
```

**Search Queries:**
```
"Search for continuous monitoring"
"What is the definition of authorization boundary?"
```

See [Full Documentation](https://github.com/ethanolivertroy/fedramp-docs-mcp/blob/main/docs/reference/tools.md) for detailed parameter info.
