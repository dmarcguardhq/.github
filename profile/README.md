# DMARCguard

**Stop other people sending email as your domain, without blocking your own.**

DMARC enforcement is the step that stops spoofing, and the step most domains put off. In our February 2026 scan of 5.5 million domains, 30.4% published a DMARC record and 12.8% enforced one. A wrong move blocks mail you send yourself.

DMARCguard gets you there in two ways:

- **Guided.** It names the services sending as your domain, tells you which record to change, and shows which senders would fail before you tighten the policy.
- **Managed.** We host and maintain your DMARC, SPF, DKIM, MTA-STS, TLS-RPT and BIMI records, so you change them in the app instead of in your DNS.

Start free with 2 domains, no credit card. The enforcement tools and hosted DNS are on paid plans, priced per domain at published prices, with no charge for mail volume. EU-hosted.

**[Check your domain, no signup][check]** · [Pricing][pricing] · [Docs][docs]

## What we build

- **[DMARCguard][home]**: the hosted service. It covers DMARC, SPF, DKIM, MTA-STS, TLS-RPT, BIMI, ARC, DANE and ARF.
- **[Parse DMARC][parser]**: our open-source report parser. One Go binary you run yourself, Apache-2.0.
- **[Free tools][tools]** and a **[Chrome extension][ext]**: check, generate and analyze records. No signup.
- **[API][api]** and **[MCP server][mcp]**: reach your domains from code or from your AI assistant.
- **[Research][research]**: our studies of how domains across the internet authenticate email.

[check]: https://dmarcguard.io/tools/domain-health-check/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=check
[home]: https://dmarcguard.io/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=home
[pricing]: https://dmarcguard.io/pricing/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=pricing
[docs]: https://dmarcguard.io/docs/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=docs
[api]: https://dmarcguard.io/docs/api/v1/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=api
[mcp]: https://dmarcguard.io/docs/mcp/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=mcp
[tools]: https://dmarcguard.io/tools/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=tools
[ext]: https://dmarcguard.io/chrome-extension/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=extension
[research]: https://dmarcguard.io/research/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=research
[parser]: https://github.com/dmarcguardhq/parse-dmarc
