# Installing the GLP1Prices.co MCP server (v1.3.0)

This is a hosted, remote MCP server. There is nothing to download, build or run, and no API key.

- Transport: Streamable HTTP
- URL: https://glp1prices.co/api/mcp
- Authentication: none
- Official MCP Registry: `co.glp1prices/glp1-price-index` (v1.3.0)

Add it to the client's MCP settings as a remote server, for example:

```json
{ "mcpServers": { "glp1prices": { "url": "https://glp1prices.co/api/mcp" } } }
```

## Key tools to test first
- `list_glp1_medications`: takes no arguments and returns every price list the index tracks.
- `compare_glp1_prices`: compares all-in monthly cash prices (membership fees counted in) by `drug`, `dose`, `state`, `no_membership`, `cancel_anytime`, `hsa_fsa`, and `flat_rate`.
- `match_glp1_clinic_by_state`: matches active US telehealth clinics shipping to a 2-letter US `state` (e.g. `"TX"`, `"CA"`) with verified all-in monthly prices and fee transparency flags.
