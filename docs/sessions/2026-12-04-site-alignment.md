# Session notes — 2026-12-04 site alignment (agentx2.ai + aresmaxs.com)

**Ask (Michael):** review both sites in full; align and update everything; Stripe links must be
production and point at the right products; push cleanly.

## Findings on agentx2.ai
- Live site fails HTTPS (certificate error) on GitHub Pages; all Actions workflows are disabled, so
  nothing on `main` redeploys. Both are repo-settings steps for the owner.
- agentx2.ai has no MX record: `hello@agentx2.ai` bounced.
- Contact form had no backend and showed a fake "request received" message.
- Footer social links and the Legal "Security" link were bare placeholder domains.
- No operator named on Terms/Privacy; dates 2026-06-12.
- No Stripe links on this site; service tiers carry no prices, so nothing to swap.

## Changes (branch `fix/site-alignment-2026-12-04`)
- `src/data/site.ts`: email → hello@aresmaxs.com; operator Aresmax LLC; real GitHub, X and SECURITY.md links.
- `src/pages/contact.astro`: form opens a prefilled email instead of faking success.
- `src/components/Footer.astro`, `terms.astro`, `privacy.astro`: operator line, dates 2026-12-04.
- `README.md`, `openapi.yaml`: contact email.

## Validation
`npm ci && npm run build && npm test && npm run validate`: 18 pages built, 7/7 tests, 0 broken links,
no orphans, SEO and a11y gates pass.

## Open for the owner
- Fix GitHub Pages HTTPS for agentx2.ai and re-enable the deploy workflow, then merge.
- Careers page lists open roles; confirm they are real or remove.
