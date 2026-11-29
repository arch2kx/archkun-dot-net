# TODO

Setup still to do after moving the site from Cloudflare Pages. The site itself went live on
https://a11n.net on 2026-11-29: pages, privacy policies and images all work. What's left is
roughly in this order. Tick each one off here when it's done, and commit the change.

- [x] **Push the migration commits.** `git push`, so GitHub matches what's on the server.
- [x] **Let a11n.net sign the guestbook (Supabase).** Visitors can read the guestbook but can't
      sign it yet. Add the new domain to the function's `ALLOWED_ORIGINS` secret:
      [docs/guestbook.md, step 1](docs/guestbook.md#1-supabase-allow-the-new-domain).
      Needs the Supabase account owner.
- [x] **Let the captcha load on a11n.net (hCaptcha).** Add the domain to the sitekey:
      [docs/guestbook.md, step 2](docs/guestbook.md#2-hcaptcha-allow-the-new-domain).
      Needs the hCaptcha account owner.
- [x] **Sign the guestbook once** on https://a11n.net/guestbook to prove both of the above:
      [docs/guestbook.md, step 4](docs/guestbook.md#4-prove-it).
- [x] **Finish moving the Supabase keep-alive.** Both secrets set on 2026-11-29 and a run by hand
      passed that day. `bb keepalive:status` shows the latest runs:
      [docs/keep-alive-setup.md](docs/keep-alive-setup.md).
- [x] **Retire the old address.** The Cloudflare Pages site was deleted on 2026-11-30 instead of
      redirected, so `arch2kx.pages.dev` no longer answers. `https://arch2kx.pages.dev` was
      dropped from `ALLOWED_ORIGINS` the same day:
      [docs/migration-from-cloudflare.md](docs/migration-from-cloudflare.md#retiring-arch2kxpagesdev).
- [x] **Pick a license for this repo.** AGPL-3.0, the same as the old site. `LICENSE` at the root
      is the old repo's file, unchanged.
