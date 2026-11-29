# tesla-key

GitHub Pages site for `tesla.skipfire.com`. It serves only the **public** key of the
Home Assistant Tesla Fleet app, at the path Tesla requires:

https://tesla.skipfire.com/.well-known/appspecific/com.tesla.3p.public-key.pem

- The matching private key is `/config/tesla_fleet.key` on the Home Assistant box (sfs08),
  generated there on 2026-11-29. It is never in this repo.
- `.nojekyll` is required: without it Pages drops the `.well-known` folder.
- DNS: Cloudflare CNAME `tesla` → `skipfire.github.io`, **DNS only** (proxy off, or Pages can't issue its certificate).
- If the key on sfs08 is ever regenerated, replace the `.pem` here, then re-pair each car's
  virtual key at https://tesla.com/_ak/tesla.skipfire.com
