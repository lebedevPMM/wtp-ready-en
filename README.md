# wtp-handover-en

**English** version of the Dubai handover services-led landing (sibling of the RU `wtp-handover-landing`). Same structure and cream WTP brand, English copy. Separate domain.

- **RU:** `handover.wtp.ae` (repo `wtp-handover-landing`)
- **EN:** `handover-en.wtp.ae` (this repo) — placeholder; set your real EN domain in `index.html` (`<link rel="canonical">`, `hreflang`, `og:url`) and in `functions/api/lead.js` (`SOURCE_DESCRIPTION`).

Both pages cross-link via `hreflang` alternates. Built from `/tmp/render_services.py` + `handover_en.json` (services-led renderer).

## Структура / Deploy

Structure mirrors the RU page (hero → problem → 9 services in 3 groups → acceptance deep-dive → why → process → team → CTA). Lead form (Name · Phone · messenger) → Bitrix24 via CF Pages Function (`SOURCE_DESCRIPTION = handover-en.wtp.ae`, TITLE `Handover EN Lead`).

```bash
npx wrangler pages project create wtp-handover-en --production-branch=main
npx wrangler pages secret put BITRIX_WEBHOOK_URL --project-name=wtp-handover-en
npx wrangler pages deploy . --project-name=wtp-handover-en --branch=main
# DNS: CNAME handover-en → wtp-handover-en.pages.dev (Proxied) → add custom domain
```

> Set the real EN domain everywhere before launch. Don't publish staging URLs in ad creative.
