# Contributing to GMV (`gmvdotdev`)

Thank you for helping make e-commerce AI tools, MCP servers, and Agent Skills transparent, accurate, and safe for merchants and developers.

---

## Where Should Your Contribution Go?

| Contribution Type | Target Repository / Surface |
| --- | --- |
| **List a third-party MCP server, Agent Skill, or e-commerce AI tool** | Open a PR or Issue in [**gmvdotdev/awesome-ecommerce-ai**](https://github.com/gmvdotdev/awesome-ecommerce-ai) or use [**gmv.dev/submit**](https://gmv.dev/submit). |
| **Bug fixes, docs, tests, or improvements to GMV first-party repos** | Open a PR directly in the specific first-party repository (e.g., [`gmvdotdev/skills`](https://github.com/gmvdotdev/skills), [`gmvdotdev/mcp`](https://github.com/gmvdotdev/mcp), [`gmvdotdev/ecommerce-toolkit-mcp`](https://github.com/gmvdotdev/ecommerce-toolkit-mcp), [`gmvdotdev/ecommerce-profit-mcp`](https://github.com/gmvdotdev/ecommerce-profit-mcp), [`gmvdotdev/storefront-cro-mcp`](https://github.com/gmvdotdev/storefront-cro-mcp), [`gmvdotdev/layout-guard`](https://github.com/gmvdotdev/layout-guard), [`gmvdotdev/theme-engine`](https://github.com/gmvdotdev/theme-engine)). |
| **Report a pricing, permission, or install-command correction** | Use the **Report a Factual or Security Correction** issue template or email `hello@gmv.dev`. |

> **First-Party Security Boundary:** Third-party standalone skills or MCP servers are **not** merged into the audited first-party plugin bundle in [`gmvdotdev/skills`](https://github.com/gmvdotdev/skills). Please submit third-party projects to [`gmvdotdev/awesome-ecommerce-ai`](https://github.com/gmvdotdev/awesome-ecommerce-ai) so we can link to your canonical repository with clear provenance.

---

## White-Hat Standards & Supply-Chain Rules

All contributions across `gmvdotdev` follow strict accuracy and security rules:

1. **No fabricated `npx -y` or install commands:** Every CLI command, package name, Docker image, or remote MCP endpoint must actually exist and be verifiable from official upstream documentation or package registries. Never invent placeholder package names.
2. **Truthful permissions & write boundaries:** Accurately declare whether a tool or MCP server is `Read-only`, `Read & write (approval-gated)`, or `Read & write`. Never claim an integration is read-only if it can mutate live store, order, customer, ad-spend, or payment data.
3. **Verifiable pricing:** State exact public pricing tiers (including free plan limits and paid starting prices) with a link to a public pricing page when commercial.
4. **Zero affiliate or tracking links:** Use canonical `https://` URLs only. Submissions containing affiliate links, referral codes, URL shorteners, or `utm_*` tracking parameters are rejected.
5. **Zero pay-to-play or reciprocal gimmicks:** GMV listings are 100% free. We never ask for GitHub stars, reciprocal backlinks, "featured on" badges, or fast-track fees to review or merge a contribution.
6. **Clean, factual copy:** Keep descriptions concise and objective. Avoid unverified superlatives, keyword stuffing, or promotional hype.

---

## Security & Responsible Disclosure

Please **do not** disclose unpatched security vulnerabilities in public GitHub issues or pull requests.

- Report security issues privately via **GitHub Security Advisories** on the affected repository or by emailing `hello@gmv.dev` (or `security@gmv.dev` for [`gmvdotdev/skills`](https://github.com/gmvdotdev/skills/blob/main/SECURITY.md)).
- Include the affected repository/listing URL, minimal reproduction steps, and expected impact.
