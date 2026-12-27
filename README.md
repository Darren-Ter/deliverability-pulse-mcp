# DeliverabilityPulse — Email Auth & DNS Hygiene Remote MCP

Audit **SPF, DMARC, MX, CAA, DNSSEC, MTA-STS, TLS-RPT, and BIMI** for any public domain in 2 seconds via Cloudflare DNS-over-HTTPS — from your AI coding assistant or browser.

- **Web Auditor (free, zero signup):** https://deliverability-pulse.tzyong990808.workers.dev
- **Remote MCP Endpoint (free, no auth):** `https://deliverability-pulse.tzyong990808.workers.dev/mcp`

## Remote MCP Config

```json
{
  "mcpServers": {
    "deliverability-pulse": {
      "url": "https://deliverability-pulse.tzyong990808.workers.dev/mcp"
    }
  }
}
```

### Exposed Tool
- **`check_email_dns`** (`{ domain: string }`) — Runs 11 live DNS checks and returns a 0–100 score, A–F grade, and copy-paste fix TXT records.

## Companion Tools
- [ShipPulse Audit](https://shippulse-audit.tzyong990808.workers.dev) — Edge speed, security headers, SEO & `llms.txt` auditor + Remote MCP
- [EdgeMCP Inspector](https://edgemcp-kit.tzyong990808.workers.dev) — Live Streamable HTTP Remote MCP inspector + starter kit

MIT — © 2026 DeliverabilityPulse Studio (`dispose@techpolyai.com`)
