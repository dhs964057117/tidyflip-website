# TidyFlip Official Website

Official landing page, Privacy Policy, and Terms of Use for **TidyFlip：Memories & clean** (`com.dhs.tidyflip.app`).

- **Live Domain**: https://tidyflip.suanss.com
- **Privacy Policy**: https://tidyflip.suanss.com/privacy.html
- **Terms of Use**: https://tidyflip.suanss.com/terms.html
- **Account & Local Data Deletion**: https://tidyflip.suanss.com/delete-account.html
- **Support**: support@suanss.com

## Cloudflare Deployment

Static assets live under `./public` (zero build step required):
- **Cloudflare Pages Build command**: *(empty)*
- **Build output directory**: `public`
- **Workers Builds / Wrangler command**: `npx wrangler deploy` (configured via `wrangler.jsonc`)
