# TidyFlip Official Website

Official landing page, Privacy Policy, and Terms of Use for **TidyFlip：Memories & clean** (`com.dhs.tidyflip.app`).

- **Live Domain**: https://tidyflip.suanss.com
- **Privacy Policy**: https://tidyflip.suanss.com/privacy.html
- **Terms of Use**: https://tidyflip.suanss.com/terms.html
- **Support**: suanss@suport.com

## Cloudflare Deployment

Static assets root directory is `.` (no build step required):
- **Cloudflare Pages Build command**: *(empty)*
- **Build output directory**: `/` or `.`
- Or deploy directly with Workers Static Assets via `wrangler.jsonc`:
  ```jsonc
  {
    "name": "tidyflip-site",
    "compatibility_date": "2026-04-01",
    "assets": {
      "directory": ".",
      "html_handling": "auto-trailing-slash"
    },
    "routes": [
      {
        "pattern": "tidyflip.suanss.com",
        "custom_domain": true
      }
    ]
  }
  ```
