# SlateRule — Open-Source Compliance & Security Tools, Open Benchmarks

[![SlateRule Live Trust Rating](https://slaterule.com/badge/slaterule.com.svg?size=pill&theme=auto)](https://slaterule.com/badges)
[![BreachRate Live Rating](https://breachrate.com/badge/breachrate.com.svg?size=pill&theme=auto)](https://breachrate.com/badges)

Free, MIT-licensed CLIs, GitHub Actions, and [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers for automated security, accessibility, email authentication, SBOM, cyber-insurance pre-checks, and B2B trust verification in CI/CD pipelines and AI coding agents — built under **[SlateRule](https://slaterule.com)**.

- **Company profile:** [SlateRule on Crunchbase](https://www.crunchbase.com/organization/slaterule)
- **Research & teardowns:** [Dev.to @karimdjermoun](https://dev.to/karimdjermoun)
- **Hub:** [slaterule.com](https://slaterule.com) · [Unified Stack Audit](https://slaterule.com/stack-audit) · [Live Trust Badges Studio](https://slaterule.com/badges)

## Portfolio of Live MIT Tools & Scanners

| Product | Focus | CLI & GitHub Action | MCP Server (npm + Registry) | Quick `npx` Command | Live Web Scanner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SlateRule** | Unified stack audit, PR Gate, Agency Pack, AI Agent Rules & Live Trust Badges | [`pr-compliance-gate`](https://github.com/karimdjermoun-svg/slaterule-pr-compliance-gate) · [`agency-audit-pack`](https://github.com/karimdjermoun-svg/slaterule-agency-audit-pack) · [`agent-rules`](https://github.com/karimdjermoun-svg/slaterule-agent-rules) · [`pre-commit`](https://github.com/karimdjermoun-svg/slaterule-pre-commit) | [Remote MCP](https://slaterule.com/mcp) (7 tools) | `https://slaterule.com/mcp` | [slaterule.com](https://slaterule.com) · [Badges](https://slaterule.com/badges) |
- **[slaterule (npm CLI)](https://www.npmjs.com/package/slaterule)** ([source](https://github.com/karimdjermoun-svg/slaterule-cli)) — `npx slaterule <domain>`: keyless 6-instrument compliance scan, GitHub/Linear/Jira remediation ticket export, and live Badge Studio SVG embedder.
| **VeriSBOM** | EU CRA SBOM, CISA KEV & license clearance | [`verisbom-cli`](https://github.com/karimdjermoun-svg/verisbom-cli) | [`verisbom-mcp`](https://github.com/karimdjermoun-svg/verisbom-mcp) | `npx -y verisbom-cli --sample cra-clean` | [verisbom.com](https://verisbom.com) |
| **DMARCPulse** | DMARC, SPF, DKIM, BIMI & MTA-STS DNS checks | [`dmarcpulse-cli`](https://github.com/karimdjermoun-svg/dmarcpulse-cli) | [`dmarcpulse-mcp`](https://github.com/karimdjermoun-svg/dmarcpulse-mcp) | `npx -y dmarcpulse-cli example.com` | [getdmarcpulse.com](https://getdmarcpulse.com) |
| **EAAPulse** | EU Accessibility Act (EAA) & WCAG 2.2 AA pre-audit | [`eaapulse-cli`](https://github.com/karimdjermoun-svg/eaapulse-cli) | [`eaapulse-mcp`](https://github.com/karimdjermoun-svg/eaapulse-mcp) | `npx -y eaapulse-cli https://example.com` | [eaapulse.com](https://eaapulse.com) |
| **ScriptVouch** | PCI DSS 4.0.1 (6.4.3 & 11.6.1) payment script & header gate | [`scriptvouch-cli`](https://github.com/karimdjermoun-svg/scriptvouch-cli) | [`scriptvouch-mcp`](https://github.com/karimdjermoun-svg/scriptvouch-mcp) | `npx -y scriptvouch-cli https://example.com` | [scriptvouch.com](https://scriptvouch.com) |
| **SignetRoom** | Cryptographic B2B trust posture (TLS, HSTS, CSP, DNSSEC, CAA, security.txt) | [`signetroom-cli`](https://github.com/karimdjermoun-svg/signetroom-cli) | [`signetroom-mcp`](https://github.com/karimdjermoun-svg/signetroom-mcp) | `npx -y signetroom-cli example.com` | [signetroom.com](https://signetroom.com) |
| **BreachRate** | Cyber-insurance security pre-check & domain posture comparison | — | — | Live pre-check & SVG badges | [breachrate.com](https://breachrate.com) · [Badges](https://breachrate.com/badges) |

npm CLI packages: `verisbom-cli`, `dmarcpulse-cli`, `eaapulse-cli`, `scriptvouch-cli`, `signetroom-cli` (all MIT).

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

<!-- github-marketplace-actions -->
## GitHub Actions Marketplace (Live CI/CD Compliance Gates)
- [VeriSBOM EU CRA SBOM Clearance Check](https://github.com/marketplace/actions/verisbom-eu-cra-sbom-clearance-check) (verisbom-cli@v0.1.0)
- [DMARCPulse DNS & DMARC Check](https://github.com/marketplace/actions/dmarcpulse-dns-dmarc-check) (dmarcpulse-cli@v0.1.0)
- [EAAPulse WCAG 2.2 / EAA Pre-Audit](https://github.com/marketplace/actions/eaapulse-wcag-2-2-eaa-pre-audit) (eaapulse-cli@v0.1.0)
- [ScriptVouch PCI 6.4.3 / 11.6.1 Checkout Gate](https://github.com/marketplace/actions/scriptvouch-pci-6-4-3-11-6-1-checkout-gate) (scriptvouch-cli@v0.1.0)
- [SignetRoom Cryptographic Posture Check](https://github.com/marketplace/actions/signetroom-cryptographic-posture-check) (signetroom-cli@v0.1.1)
<!-- /github-marketplace-actions -->

## Open-Data Benchmarks (CC BY 4.0)

| Benchmark | Live Study | Open Dataset Repo | DOI |
| :--- | :--- | :--- | :--- |
| **VeriSBOM** EU CRA SBOM & Security Readiness *(75 OSS repos: 9.3% attach SBOM release assets)* | [oss-cra-readiness](https://verisbom.com/benchmarks/oss-cra-readiness) | [verisbom-cra-readiness-benchmark](https://github.com/karimdjermoun-svg/verisbom-cra-readiness-benchmark) | — |
| **DMARCPulse** DMARC Adoption *(75 domains: 78.7% `p=reject`, 56.0% BIMI)* | [dmarc-adoption](https://getdmarcpulse.com/benchmarks/dmarc-adoption) | [dmarc-adoption-benchmark](https://github.com/karimdjermoun-svg/dmarc-adoption-benchmark) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25587691.svg)](https://doi.org/10.5281/zenodo.25587691) |
| **EAAPulse** EU E-Commerce EAA Index *(52 EU stores: 73.4 avg score, 28.8% missing alt)* | [eu-ecommerce-eaa-index](https://eaapulse.com/benchmarks/eu-ecommerce-eaa-index) | [eu-eaa-accessibility-benchmark](https://github.com/karimdjermoun-svg/eu-eaa-accessibility-benchmark) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25587695.svg)](https://doi.org/10.5281/zenodo.25587695) |
| **ScriptVouch** PCI 6.4.3 SRI Index *(53 domains: 69.8% CSP, 5.7% SRI)* | [pci-6-4-3-sri-index](https://scriptvouch.com/benchmarks/pci-6-4-3-sri-index) | [scriptvouch-pci-sri-benchmark](https://github.com/karimdjermoun-svg/scriptvouch-pci-sri-benchmark) | — |
| **SignetRoom** B2B Trust Center Index *(75 B2B SaaS: 62.7% trust centers, 69.3% `security.txt`)* | [b2b-trust-center-index](https://signetroom.com/benchmarks/b2b-trust-center-index) | [signetroom-trust-center-benchmark](https://github.com/karimdjermoun-svg/signetroom-trust-center-benchmark) | — |

Zenodo records: [DMARC Adoption Benchmark](https://zenodo.org/records/25587692) · [EU EAA & WCAG 2.2 AA Benchmark](https://zenodo.org/records/25587696)

## Free Browser Utilities

| Venture | Tools |
| :--- | :--- |
| **SlateRule** | [Agency Audit Pack](https://slaterule.com/tools/agency-audit-pack) · [Live Trust Badges Studio](https://slaterule.com/badges) |
| **VeriSBOM** | [CRA Classifier](https://verisbom.com/tools/cra-classifier) · [OpenVEX Generator](https://verisbom.com/tools/openvex-generator) |
| **DMARCPulse** | [SPF Lookup Counter](https://getdmarcpulse.com/tools/spf-lookup-counter) · [DMARC Rollout Builder](https://getdmarcpulse.com/tools/dmarc-rollout-builder) |
| **EAAPulse** | [EAA Applicability](https://eaapulse.com/tools/eaa-applicability) · [WCAG Contrast Audit](https://eaapulse.com/tools/wcag-contrast-audit) |
| **ScriptVouch** | [CSP Generator](https://scriptvouch.com/tools/csp-generator) · [PCI 6.4.3 Inventory CSV](https://scriptvouch.com/tools/pci-643-inventory-csv) |
| **SignetRoom** | [`security.txt` Generator](https://signetroom.com/tools/security-txt-generator) · [Subprocessor Diff](https://signetroom.com/tools/subprocessor-diff) |
| **BreachRate** | [Domain Posture Comparison](https://breachrate.com/compare-domains) · [Cyber-Insurance Pre-Check](https://breachrate.com/tools/cyber-insurance-precheck) |

## Package Managers & AI Coding Assistants

- **Homebrew (macOS/Linux):** `brew tap karimdjermoun-svg/tap` ([homebrew-tap](https://github.com/karimdjermoun-svg/homebrew-tap))
- **Scoop (Windows):** `scoop bucket add karimdjermoun-svg https://github.com/karimdjermoun-svg/scoop-bucket` ([scoop-bucket](https://github.com/karimdjermoun-svg/scoop-bucket))
- **AI Coding Assistant Pack (Cursor `.mdc`, `CLAUDE.md`, `AGENTS.md`, `mcp.json`):** [slaterule-agent-skills](https://github.com/karimdjermoun-svg/slaterule-agent-skills)

## License

All CLI, GitHub Action, and MCP server repositories listed above are released under the **MIT License**. Open benchmark datasets are released under **CC BY 4.0**.

### Archived Open Datasets (Zenodo DOIs, CC BY 4.0)
- DMARCPulse (Email Auth): [`10.5281/zenodo.25587691`](https://doi.org/10.5281/zenodo.25587691)
- EAAPulse (WCAG 2.2 / EU EAA): [`10.5281/zenodo.25587695`](https://doi.org/10.5281/zenodo.25587695)
- VeriSBOM (OSS EU CRA Readiness): [`10.5281/zenodo.25588198`](https://doi.org/10.5281/zenodo.25588198)
- ScriptVouch (PCI DSS 6.4.3 CSP & SRI): [`10.5281/zenodo.25588201`](https://doi.org/10.5281/zenodo.25588201)
- SignetRoom (B2B Trust Center & security.txt): [`10.5281/zenodo.25588203`](https://doi.org/10.5281/zenodo.25588203)
