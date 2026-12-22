# Karim Djermoun — Open-Source Compliance & Security Tools

Free, MIT-licensed CLIs, GitHub Actions, and [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers for automated security, accessibility, email authentication, SBOM, and B2B trust verification in CI/CD pipelines and AI coding agents.

## Portfolio of Live MIT Tools

| Venture | Focus | CLI & GitHub Action | MCP Server (npm + Registry) | Quick `npx` Command | Live Web Scanner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VeriSBOM** | EU CRA SBOM, CISA KEV & license clearance | [`verisbom-cli`](https://github.com/karimdjermoun-svg/verisbom-cli) | [`verisbom-mcp`](https://github.com/karimdjermoun-svg/verisbom-mcp) | `npx -y verisbom-cli --sample cra-clean` | [verisbom.com](https://verisbom.com) |
| **DMARCPulse** | DMARC, SPF, DKIM, BIMI & MTA-STS DNS checks | [`dmarcpulse-cli`](https://github.com/karimdjermoun-svg/dmarcpulse-cli) | [`dmarcpulse-mcp`](https://github.com/karimdjermoun-svg/dmarcpulse-mcp) | `npx -y dmarcpulse-cli example.com` | [getdmarcpulse.com](https://getdmarcpulse.com) |
| **EAAPulse** | EU Accessibility Act (EAA) & WCAG 2.2 AA pre-audit | [`eaapulse-cli`](https://github.com/karimdjermoun-svg/eaapulse-cli) | [`eaapulse-mcp`](https://github.com/karimdjermoun-svg/eaapulse-mcp) | `npx -y eaapulse-cli https://example.com` | [eaapulse.com](https://eaapulse.com) |
| **ScriptVouch** | PCI DSS 4.0.1 (6.4.3 & 11.6.1) payment script & header gate | [`scriptvouch-cli`](https://github.com/karimdjermoun-svg/scriptvouch-cli) | [`scriptvouch-mcp`](https://github.com/karimdjermoun-svg/scriptvouch-mcp) | `npx -y scriptvouch-cli https://example.com` | [scriptvouch.com](https://scriptvouch.com) |
| **SignetRoom** | Cryptographic B2B trust posture (TLS, HSTS, CSP, DNSSEC, CAA, security.txt) | [`signetroom-cli`](https://github.com/karimdjermoun-svg/signetroom-cli) | [`signetroom-mcp`](https://github.com/karimdjermoun-svg/signetroom-mcp) | `npx -y signetroom-cli example.com` | [signetroom.com](https://signetroom.com) |

## Using the MCP Servers

All five MCP servers are published on npm and listed on the official MCP Registry (`io.github.karimdjermoun-svg/*`). Add any server to Claude Desktop, Cursor, or any MCP-compatible client:

```json
{
  "mcpServers": {
    "verisbom": { "command": "npx", "args": ["-y", "verisbom-mcp"] },
    "dmarcpulse": { "command": "npx", "args": ["-y", "dmarcpulse-mcp"] },
    "eaapulse": { "command": "npx", "args": ["-y", "eaapulse-mcp"] },
    "scriptvouch": { "command": "npx", "args": ["-y", "scriptvouch-mcp"] },
    "signetroom": { "command": "npx", "args": ["-y", "signetroom-mcp"] }
  }
}
```

## License

All CLI, GitHub Action, and MCP server repositories listed above are released under the **MIT License**.
