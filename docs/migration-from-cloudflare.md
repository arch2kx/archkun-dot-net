# Moving the site from Cloudflare Pages

Until November 2026 arch2kx's site lived on Cloudflare Pages at `arch2kx.pages.dev`, built from
the GitHub repo [arch2kx/arch2kx-site](https://github.com/arch2kx/arch2kx-site). On 2026-11-29
it moved here and went live on https://a11n.net, served by nginx on our DigitalOcean droplet.

Two commits did it:

```
34d3890 reference: snapshot of arch2kx/arch2kx-site at 8d85486 (Cloudflare Pages)
ae7e504 site: move arch2kx's site over from Cloudflare Pages
```

The first is a plain copy, so `git show ae7e504` shows every change the move needed.

## What went where

The old repo was exported with `git archive` at commit `8d85486`, which copies only the files
git tracks (all 72 of them) and nothing stray like `node_modules/`. That snapshot sits in
`reference/arch2kx-site/` and is never edited or deployed. The folder on disk at
`~/dev/arch2kx/arch2kx-site` wasn't touched either.

From the snapshot, the working copies went here:

| Old place | New place | Changed? |
|---|---|---|
| `index.html`, `css/`, `js/`, `images/`, `sounds/`, `favicon_io/`, `privacy/` | `site/` | no |
| `_redirects` | `config/nginx/a11n.net.conf` | rewritten for nginx, see below |
| `package.json`, `package-lock.json`, `tsconfig.json` | repo root | `tsconfig.json` now builds `site/js/*.ts` |
| `scripts/preload-images.mjs` | `scripts/` | reads and writes `site/index.html` |
| `supabase/` | `supabase/` | new domains in the `ALLOWED_ORIGINS` fallback |
| `LICENSE` (AGPL-3.0) | repo root | no, it covers the whole repo now |
| `.github/workflows/supabase-revive.yml` | `.github/workflows/` | no, moved on 2026-11-29 after the old repo was archived |
| `.nojekyll`, `mockup/`, `.impeccable/`, `README.md` | only in `reference/` | not needed to serve the site |

## What had to change, and why

### Links like /about need a fallback

The site has one HTML page. `/about`, `/projects`, `/fun-stuff` and `/guestbook` aren't files:
`site/js/theme.js` reads the address and shows the matching section, and uses
`history.pushState` to change the address as you click around.

That only works if the server answers `/about` with `index.html`. Cloudflare did that because of
one line in `_redirects`:

```
/* /index.html 200
```

nginx doesn't read `_redirects`, so `config/nginx/a11n.net.conf` says the same thing its own way:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Read it left to right: serve the file if there is one, then the folder's `index.html` (that's how
`/privacy/seiasinger/` works), and otherwise the home page. Take that line out and every section
link becomes a 404.

Images are the exception. A missing `.png` or `.webp` gets a real 404 instead of the home page, so a
broken image path shows up in the browser's console instead of quietly loading HTML.

### Things Cloudflare did for free

Cloudflare compresses files and caches them on its own. Plain nginx needs telling:

- **Compression.** Ubuntu's nginx only gzips HTML. The site config adds CSS, JavaScript, JSON,
  SVG and the manifest. The home page goes from 24 KB to about 5 KB over the wire, and
  `styles.css` from 27 KB to 8 KB.
- **Caching.** Images, sounds and favicons get `Cache-Control: max-age=86400` (one day). CSS and
  JS don't, on purpose. Their filenames never change, so a long cache would keep showing visitors
  the old styles after a deploy.
- **The `.webmanifest` type.** Ubuntu's `/etc/nginx/mime.types` has no entry for it, so the
  config adds `application/manifest+json`.

### TypeScript next to the JavaScript

The scripts are written in TypeScript (`site/js/*.ts`) and the compiled `.js` is committed beside
them. Browsers only load the `.js`. Running `npx tsc` from the repo root rebuilds them, and during
the move that rebuild matched the committed `.js` byte for byte. `bb deploy` leaves `.ts` and
`.map` files off the server.

## How it was checked

First on the laptop, in a throwaway nginx 1.24 container (the same version the droplet runs), then
on the live site after `bb provision` and `bb deploy`. This is the live check, and you can rerun it
any time:

```sh
for p in / /about /guestbook /privacy/seiasinger/ /css/styles.css /favicon_io/site.webmanifest /images/arona.webp /images/nope.png; do
  curl -s -o /dev/null -H 'Accept-Encoding: gzip' \
    -w "%{http_code} %{content_type} gz=%header{content-encoding} cache=%header{cache-control}  $p\n" \
    https://a11n.net$p
done
```

What it printed on 2026-11-29:

```
200 text/html gz=gzip cache=  /
200 text/html gz=gzip cache=  /about
200 text/html gz=gzip cache=  /guestbook
200 text/html gz=gzip cache=  /privacy/seiasinger/
200 text/css gz=gzip cache=  /css/styles.css
200 application/manifest+json gz=gzip cache=max-age=86400  /favicon_io/site.webmanifest
200 image/webp gz= cache=max-age=86400  /images/arona.webp
404 text/html gz=gzip cache=  /images/nope.png
```

`.webp` shows no gzip, which is correct. Images are compressed already, and squeezing them again
wastes CPU for nothing.

To try the nginx config without touching the server:

```sh
docker run -d --name a11n-test -p 127.0.0.1::80 \
  -v "$PWD/site:/var/www/a11n.net:ro" \
  -v "$PWD/config/nginx/a11n.net.conf:/etc/nginx/conf.d/default.conf:ro" nginx:1.24
docker port a11n-test 80          # prints the free port Docker picked
docker rm -f a11n-test            # when you're done
```

If you edit the config while the container runs, `docker restart a11n-test` instead of reloading
nginx inside it. Docker keeps showing a mounted single file as it was when the container started,
so an in-place reload reads a cut-off copy and fails with `unexpected end of file`.

## Retiring arch2kx.pages.dev

**Done 2026-11-30, differently from the plan below:** the Cloudflare Pages site was deleted rather
than redirected, so `arch2kx.pages.dev` no longer answers at all, and old links to it are dead.
`https://arch2kx.pages.dev` was taken out of `ALLOWED_ORIGINS` the same day. The plan is kept
for the record.

Leave the Cloudflare site up until the guestbook works on a11n.net (see [guestbook.md](guestbook.md)).
After that the old address can send visitors here. In the `arch2kx/arch2kx-site` repo, swap the one
line in `_redirects` for:

```
/* https://a11n.net/:splat 301
```

`:splat` carries the rest of the path along, so `arch2kx.pages.dev/about` lands on
`a11n.net/about`. Cloudflare redeploys on push. Check it with
`curl -sI https://arch2kx.pages.dev/about | grep -i location`, which should print
`location: https://a11n.net/about`. Once nobody signs the guestbook from the old address, take
`https://arch2kx.pages.dev` out of `ALLOWED_ORIGINS` too.

That change goes in the old repo, so whoever owns it makes the call.
