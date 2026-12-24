# Karim Djermoun — Open-Source Compliance & Security Tools

[![SlateRule Live Trust Rating](https://slaterule.com/badge/slaterule.com.svg?size=pill&theme=auto)](https://slaterule.com/badges)
[![BreachRate Live Rating](https://breachrate.com/badge/breachrate.com.svg?size=pill&theme=auto)](https://breachrate.com/badges)

Free, MIT-licensed CLIs, GitHub Actions, and [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers for automated security, accessibility, email authentication, SBOM, cyber-insurance pre-checks, and B2B trust verification in CI/CD pipelines and AI coding agents — built under **[SlateRule](https://slaterule.com)**.

## Portfolio of Live MIT Tools & Scanners

| Product | Focus | CLI & GitHub Action | MCP Server (npm + Registry) | Quick `npx` Command | Live Web Scanner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SlateRule** | Unified stack audit, Agency Audit Pack & Live Trust Badges Studio | — | — | Live SVG badges & stack checks | [slaterule.com](https://slaterule.com) · [Badges](https://slaterule.com/badges) |
| **VeriSBOM** | EU CRA SBOM, CISA KEV & license clearance | [`verisbom-cli`](https://github.com/karimdjermoun-svg/verisbom-cli) | [`verisbom-mcp`](https://github.com/karimdjermoun-svg/verisbom-mcp) | `npx -y verisbom-cli --sample cra-clean` | [verisbom.com](https://verisbom.com) |
| **DMARCPulse** | DMARC, SPF, DKIM, BIMI & MTA-STS DNS checks | [`dmarcpulse-cli`](https://github.com/karimdjermoun-svg/dmarcpulse-cli) | [`dmarcpulse-mcp`](https://github.com/karimdjermoun-svg/dmarcpulse-mcp) | `npx -y dmarcpulse-cli example.com` | [getdmarcpulse.com](https://getdmarcpulse.com) |
| **EAAPulse** | EU Accessibility Act (EAA) & WCAG 2.2 AA pre-audit | [`eaapulse-cli`](https://github.com/karimdjermoun-svg/eaapulse-cli) | [`eaapulse-mcp`](https://github.com/karimdjermoun-svg/eaapulse-mcp) | `npx -y eaapulse-cli https://example.com` | [eaapulse.com](https://eaapulse.com) |
| **ScriptVouch** | PCI DSS 4.0.1 (6.4.3 & 11.6.1) payment script & header gate | [`scriptvouch-cli`](https://github.com/karimdjermoun-svg/scriptvouch-cli) | [`scriptvouch-mcp`](https://github.com/karimdjermoun-svg/scriptvouch-mcp) | `npx -y scriptvouch-cli https://example.com` | [scriptvouch.com](https://scriptvouch.com) |
| **SignetRoom** | Cryptographic B2B trust posture (TLS, HSTS, CSP, DNSSEC, CAA, security.txt) | [`signetroom-cli`](https://github.com/karimdjermoun-svg/signetroom-cli) | [`signetroom-mcp`](https://github.com/karimdjermoun-svg/signetroom-mcp) | `npx -y signetroom-cli example.com` | [signetroom.com](https://signetroom.com) |
| **BreachRate** | Cyber-insurance security pre-check & domain posture comparison | — | — | Live pre-check & SVG badges | [breachrate.com](https://breachrate.com) · [Badges](https://breachrate.com/badges) |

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

## Open Benchmarks & Free Browser Tools

- **Weekly Open-Data Benchmark:** [`web-trust-weekly-movers`](https://github.com/karimdjermoun-svg/web-trust-weekly-movers) — CC BY 4.0 dated weekly snapshots and diffs of passive public web-trust grades across 20 major domains.

| Venture | 2026 Primary Research Benchmark | Free Browser Utilities |
| :--- | :--- | :--- |
| **SlateRule** | [Unified Stack Audit](https://slaterule.com/stack-audit) | [Agency Audit Pack](https://slaterule.com/tools/agency-audit-pack) · [Live Trust Badges Studio](https://slaterule.com/badges) |
| **VeriSBOM** | [OSS CRA Readiness](https://verisbom.com/benchmarks/oss-cra-readiness) *(75 OSS repos: only 9.3% ship SBOM release assets)* | [CRA Classifier](https://verisbom.com/tools/cra-classifier) · [OpenVEX Generator](https://verisbom.com/tools/openvex-generator) |
| **DMARCPulse** | [DMARC Adoption Index](https://getdmarcpulse.com/benchmarks/dmarc-adoption) *(75 domains: 78.7% `p=reject`, 56.0% BIMI)* | [SPF Lookup Counter](https://getdmarcpulse.com/tools/spf-lookup-counter) · [DMARC Rollout Builder](https://getdmarcpulse.com/tools/dmarc-rollout-builder) |
| **EAAPulse** | [EU E-Commerce EAA Index](https://eaapulse.com/benchmarks/eu-ecommerce-eaa-index) *(52 EU stores: 73.4 avg score, 28.8% missing alt)* | [EAA Applicability](https://eaapulse.com/tools/eaa-applicability) · [WCAG Contrast Audit](https://eaapulse.com/tools/wcag-contrast-audit) |
| **ScriptVouch** | [PCI 6.4.3 SRI Index](https://scriptvouch.com/benchmarks/pci-6-4-3-sri-index) *(53 domains: 69.8% CSP, only 5.7% SRI)* | [CSP Generator](https://scriptvouch.com/tools/csp-generator) · [PCI 6.4.3 Inventory CSV](https://scriptvouch.com/tools/pci-643-inventory-csv) |
| **SignetRoom** | [B2B Trust Center Index](https://signetroom.com/benchmarks/b2b-trust-center-index) *(75 B2B SaaS: 62.7% Trust Centers, 69.3% `security.txt`)* | [`security.txt` Generator](https://signetroom.com/tools/security-txt-generator) · [Subprocessor Diff](https://signetroom.com/tools/subprocessor-diff) |
| **BreachRate** | [Domain Posture Comparison](https://breachrate.com/compare-domains) | [Cyber-Insurance Pre-Check](https://breachrate.com/tools/cyber-insurance-precheck) · [Live Badges](https://breachrate.com/badges) |

## License

All CLI, GitHub Action, and MCP server repositories listed above are released under the **MIT License**.

<!-- github-marketplace-actions -->
### GitHub Actions Marketplace (Live CI/CD Compliance Gates)
- [VeriSBOM EU CRA SBOM Clearance Check](https://github.com/marketplace/actions/verisbom-eu-cra-sbom-clearance-check) (verisbom-cli@v0.1.0)
- [DMARCPulse DNS & DMARC Check](https://github.com/marketplace/actions/dmarcpulse-dns-dmarc-check) (dmarcpulse-cli@v0.1.0)
- [EAAPulse WCAG 2.2 / EAA Pre-Audit](https://github.com/marketplace/actions/eaapulse-wcag-2-2-eaa-pre-audit) (eaapulse-cli@v0.1.0)
- [ScriptVouch PCI 6.4.3 / 11.6.1 Checkout Gate](https://github.com/marketplace/actions/scriptvouch-pci-6-4-3-11-6-1-checkout-gate) (scriptvouch-cli@v0.1.0)
- [SignetRoom Cryptographic Posture Check](https://github.com/marketplace/actions/signetroom-cryptographic-posture-check) (signetroom-cli@v0.1.1)
<!-- /github-marketplace-actions -->

### Package Managers & Open-Data Benchmarks
- **Homebrew (macOS/Linux):** `brew tap karimdjermoun-svg/tap` ([homebrew-tap](https://github.com/karimdjermoun-svg/homebrew-tap))
- **Scoop (Windows):** `scoop bucket add karimdjermoun-svg https://github.com/karimdjermoun-svg/scoop-bucket` ([scoop-bucket](https://github.com/karimdjermoun-svg/scoop-bucket))
- **DMARC Benchmark (CC BY 4.0):** [dmarc-adoption-benchmark](https://github.com/karimdjermoun-svg/dmarc-adoption-benchmark)
- **EU EAA Accessibility Benchmark (CC BY 4.0):** [eu-eaa-accessibility-benchmark](https://github.com/karimdjermoun-svg/eu-eaa-accessibility-benchmark)
- **AI Coding Assistant Pack (Cursor `.mdc`, `CLAUDE.md`, `AGENTS.md`, `mcp.json`):** [slaterule-agent-skills](https://github.com/karimdjermoun-svg/slaterule-agent-skills)
