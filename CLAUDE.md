# CLAUDE.md: archkun-dot-net

This repo is the website [a11n.net](https://a11n.net) and the small server it runs on. The
person you're working with is a young developer who is learning. Treat every session as a
chance to teach as well as to get things done.

## New laptop, or ssh / `bb status` failing?

Follow [SETUP.md](SETUP.md) before anything else. It checks the ssh key, ssh config, server host
key, tools and GitHub login one step at a time.

Never run `ssh-keygen` to create a key, and never overwrite `~/.ssh/id_ed25519_max`. The server
only trusts the key the owner hands out; a freshly generated key with that name is what locked
this laptop out the first time. Never print a private key.

## How to work with them

- Explain what you're about to do and why, in plain words, before you do it. Short is fine.
- When a command is new to them, say what it does in one sentence. Mention the one flag that
  matters, not all of them.
- Prefer small steps they can see working (edit, look at it in the browser, deploy) over one big
  change.
- When something breaks, show them how you worked out the cause, so they can do it next time.
- If they ask you to just do it, do it. Teaching is the default, not a toll.
- Encourage them to commit often, with messages that say what changed.

## The project

| Path | What it is |
|---|---|
| `TODO.md` | Open setup work from the Cloudflare move. Check it at the start of a session; tick items when done |
| `docs/` | `migration-from-cloudflare.md` (what moved and why), `guestbook.md` (Supabase + hCaptcha setup), `releasing.md` (tags, GitHub Releases, repo topics) and `releases/` (each release's notes) |
| `site/` | The website. `site/index.html` is the home page. Plain HTML, CSS and JS |
| `site/js/*.ts` | TypeScript sources. `npx tsc` rebuilds the `.js` beside them; commit both. `bb deploy` skips `.ts` and `.map` |
| `.github/workflows/supabase-revive.yml` | Supabase keep-alive on GitHub Actions. Needs repo secrets `SUPABASE_ACCESS_TOKEN` and `SUPABASE_ANON_KEY`; never print or ask for the token's value |
| `supabase/` | Guestbook backend (table rules + `guestbook-sign` function) hosted on Supabase, not on the droplet |
| `reference/arch2kx-site/` | Frozen copy of the old Cloudflare Pages repo (commit `8d85486`). Read it, never edit or deploy it |
| `config/nginx/a11n.net.conf` | nginx config that serves `site/` |
| `bb.edn` | [babashka](https://babashka.org) tasks that set up the server and publish the site |
| `README.md` | Setup for a new laptop (ssh key, `~/.ssh/config`, cloning) |

The server is a DigitalOcean droplet in Sydney: Ubuntu 24.04, 1 vCPU, 1 GB RAM, 35 GB disk,
IP `168.144.163.76`. nginx serves `/var/www/a11n.net`, Let's Encrypt provides https and
renews itself, and the ufw firewall only allows ssh, http and https.

## Tasks

```sh
bb status      # read-only health check: nginx, firewall, certificate, http/https answers
bb deploy      # copy site/ to the server; live immediately
bb provision   # install/repair nginx, certbot, firewall, nginx site (safe to re-run)
bb tls         # (re)issue the Let's Encrypt certificate
bb keys:add    # add keys/*.pub to root's authorized_keys (append-only)
bb keys:remove keys/<name>.pub  # take one key off (backup kept; refuses the last key). Ask first
bb ssh         # shell on the server as root
bb keepalive:setup   # set the keep-alive workflow's GitHub secrets; the person pastes the token
bb keepalive:run     # run the keep-alive on GitHub now and wait for pass/fail
bb keepalive:status  # read-only: last keep-alive runs, secret names
```

The tasks reach the server through the `a11n` alias in `~/.ssh/config` (see README step 2).
If `ssh a11n` doesn't work, fix that first; nothing else will work without it.

## The everyday loop

1. Edit files in `site/`.
2. Check it with `python3 -m http.server 0 -d site` (prints the port it picked). Opening the file
   straight from disk breaks the `/`-rooted links.
3. `bb deploy`, then reload https://a11n.net.
4. `git add <files>` by name, `git commit`, `git push`.

Keep the site plain HTML/CSS/JS unless they ask for more. If a build tool ever gets added, the
built output still has to end up in a folder `bb deploy` copies, and the README needs a line
about it.

## Rules for the server (you're logged in as root, so these matter)

- **Every change to the server goes through a `bb` task in `bb.edn`.** If something needs
  installing or configuring, add or extend a task, commit it, then run it. A change typed into
  the server by hand is lost when the server is rebuilt, and nobody remembers what it was.
- **Ask before anything you can't undo**: deleting files on the server, `apt remove`,
  rebooting, editing firewall rules, or anything with `rm -rf`.
- **Never edit `/root/.ssh/authorized_keys` by hand, and never touch the ufw `OpenSSH` rule.** New
  keys go in `keys/` as a `.pub` file and on via `bb keys:add`, which only appends. Getting either wrong
  locks everyone out of the server, and the only fix is the DigitalOcean web console.
- **Don't hand-edit `/etc/nginx/sites-available/a11n.net` on the server.** Change
  `config/nginx/a11n.net.conf` here and run `bb provision`, which also puts the https part back.
- **Don't create, resize or delete droplets, DNS records or anything else in DigitalOcean.**
  Those cost money or take the site down, and they belong to the account owner. Explain what's
  needed and let them ask the owner.
- Read-only commands are always fine: `bb status`, `systemctl status nginx`, `journalctl`,
  `df -h`, `free -m`, `tail /var/log/nginx/error.log`.

## Git

- Stage files by name. Never `git add -A`, `git add .` or `git add -u`; they sweep in stray
  files.
- Never commit secrets: private keys (`id_*` without `.pub`), passwords, tokens, `.env` files.
  `.gitignore` blocks the common ones, but check `git status` before committing.
- Commit messages say what changed: `site: add an about page`, `nginx: cache images for a day`.

## Things that will trip you up

- **`/about`, `/projects`, `/fun-stuff` and `/guestbook` aren't files.** `site/js/theme.js` routes them
  in the browser, and the nginx `try_files ... /index.html` fallback serves the home page for any
  path that isn't a file. Removing that fallback breaks those links. It's the nginx version of
  the old Cloudflare `_redirects` rule.
- **The guestbook depends on two outside services.** Its Supabase function only accepts origins in
  its `ALLOWED_ORIGINS` secret, and hCaptcha only works on domains listed for its sitekey. Both
  are set in those services' dashboards by the site owner, not in this repo. `docs/guestbook.md`
  has the steps and a read-only `curl` check that shows which sites the function accepts. Never
  put the Supabase service-role key or the hCaptcha secret in the repo; only the anon key and
  the sitekey are public.
- **A browser still shows the old page after `bb deploy`.** It's the browser cache. Hard-reload
  (Cmd+Shift+R or Ctrl+Shift+R).
- **`Permission denied (publickey)`.** ssh isn't offering the right key. The `a11n` host block
  needs `IdentityFile ~/.ssh/id_ed25519_max` and `IdentitiesOnly yes`; `ssh -v a11n` shows which
  keys it tried.
- **The 1 GB of RAM is small.** Big installs (databases, heavy Node builds, game servers) can run
  it out of memory. Check `free -m` first and talk it through before installing anything large.
- **`bb tls` says a name doesn't resolve.** It asks Google's public DNS. Wait a few minutes after
  any DNS change and try again.
