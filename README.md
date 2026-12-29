# Stripe, Bank KYC & AI-Agent GEO Readiness GitHub Action

Prevent sudden **US Stripe 25% rolling reserves**, **first-payout account freezes**, **Mercury / Airwallex entity-ownership KYC rejections**, and **missing AI-Agent `/llms.txt` discovery** before every production deploy.

Zero API keys, zero secrets, and `$0.00` LLM token cost — powered by the deterministic 12-point HTTP readiness engine at [OnePersonCompany.com](https://onepersoncompany.com/stripe-kyc-website-scanner).

## Quick Start (`.github/workflows/kyc-readiness.yml`)

```yaml
name: Stripe & Bank KYC Readiness Gate
on:
  schedule:
    - cron: "0 9 * * 1"
  workflow_dispatch:

jobs:
  kyc-audit:
    runs-on: ubuntu-latest
    steps:
      - name: Audit Live Domain for Stripe Underwriting & Neobank KYC
        uses: xq002011-cpu/stripe-kyc-readiness-action@v1
        with:
          domain: "yourdomain.com"
          strict: "true"
```

## Instant Remediation & Companion 48-Tool MCP Server

- **Live Visual Scanner & Personalized Next.js/HTML File Preview**: https://onepersoncompany.com/stripe-kyc-website-scanner
- **Remote Streamable-HTTP MCP Endpoint (Cursor / Claude / VS Code)**: `https://onepersoncompany.com/mcp`
