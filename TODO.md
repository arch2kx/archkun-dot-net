# TODO

Setup still to do after moving the site from Cloudflare Pages. The site itself went live on
https://a11n.net on 2026-11-29: pages, privacy policies and images all work. What's left is
roughly in this order. Tick each one off here when it's done, and commit the change.

- [x] **Push the migration commits.** `git push`, so GitHub matches what's on the server.
- [ ] **Let a11n.net sign the guestbook (Supabase).** Visitors can read the guestbook but can't
      sign it yet. Add the new domain to the function's `ALLOWED_ORIGINS` secret:
      [docs/guestbook.md, step 1](docs/guestbook.md#1-supabase-allow-the-new-domain).
      Needs the Supabase account owner.
- [ ] **Let the captcha load on a11n.net (hCaptcha).** Add the domain to the sitekey:
      [docs/guestbook.md, step 2](docs/guestbook.md#2-hcaptcha-allow-the-new-domain).
      Needs the hCaptcha account owner.
- [ ] **Sign the guestbook once** on https://a11n.net/guestbook to prove both of the above:
      [docs/guestbook.md, step 4](docs/guestbook.md#4-prove-it).
- [ ] **Finish moving the Supabase keep-alive.** The old repo is archived, so its workflow stopped
      after 2026-11-27. The workflow is now in this repo's `.github/workflows/`, but it can't run
      until its two secrets are set, and then it needs one run by hand to prove it:
      [docs/keep-alive-setup.md](docs/keep-alive-setup.md) (`bb keepalive:setup`, then
      `bb keepalive:run`). `SUPABASE_ANON_KEY` was set on 2026-11-29. The access token is still
      to do.
      Do this before 2026-12-04 or so, about a week after the last successful run, or Supabase
      may pause the project.
- [ ] **Point the old address at the new one.** Once the guestbook works here, make
      `arch2kx.pages.dev` redirect to a11n.net:
      [docs/migration-from-cloudflare.md](docs/migration-from-cloudflare.md#retiring-arch2kxpagesdev).
      Then drop `https://arch2kx.pages.dev` from `ALLOWED_ORIGINS`.
- [x] **Pick a license for this repo.** AGPL-3.0, the same as the old site. `LICENSE` at the root
      is the old repo's file, unchanged.
