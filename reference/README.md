# reference/

`arch2kx-site/` is the old site exactly as it was on Cloudflare Pages: every tracked file of
[arch2kx/arch2kx-site](https://github.com/arch2kx/arch2kx-site) at commit `8d85486`
("Update README to reflect my changes"), exported with `git archive`.

It's here to look things up in. Nothing in it is deployed, and edits belong in `site/`,
`supabase/` or the root tooling instead. The pieces that were moved and changed:

| Old place | New place | Change |
|---|---|---|
| `index.html`, `css/`, `js/`, `images/`, `sounds/`, `favicon_io/`, `privacy/` | `site/` | none |
| `_redirects` (`/* /index.html 200`) | `config/nginx/a11n.net.conf` | rewritten as `try_files $uri $uri/ /index.html` |
| `package.json`, `package-lock.json`, `tsconfig.json` | repo root | `tsconfig.json` gained `"include": ["site/js/*.ts"]` |
| `scripts/preload-images.mjs` | `scripts/` | reads and writes `site/index.html` |
| `supabase/` | `supabase/` | `ALLOWED_ORIGINS` fallback adds `https://a11n.net` and `https://www.a11n.net` |
| `LICENSE` (AGPL-3.0) | repo root | none |
| `.github/workflows/supabase-revive.yml` | `.github/workflows/` | none |
| `.nojekyll`, `mockup/`, `.impeccable/`, `README.md` | stay here only | not needed to serve the site |
