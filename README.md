# arch2kx-dot-net

The website and server behind [a11n.net](https://a11n.net). It's my personal site, moved here
from Cloudflare Pages in November 2026.

It's plain HTML, CSS and JavaScript served by nginx on a small DigitalOcean droplet in Sydney.
Everything that changes the server is a `bb` task in this repo, so I can rebuild the whole thing
without remembering what I typed into it.

Some setup from the move is still open, mostly for the guestbook. [TODO.md](TODO.md) has the
checklist and [docs/](docs/) explains each step.

## What's where

| Path | What it is |
|---|---|
| `site/` | The website. `site/index.html` is the page you see at a11n.net |
| `site/js/*.ts` | TypeScript sources. `npx tsc` rebuilds the `.js` next to them, and only the `.js` is deployed |
| `supabase/` | The guestbook's database rules and `guestbook-sign` function. These run on Supabase, not my server |
| `config/nginx/a11n.net.conf` | The nginx config that serves `site/` |
| `bb.edn` | The tasks that set up the server and publish the site |
| `keys/` | Public ssh keys (`.pub` only) that `bb keys:add` puts on the server |
| `docs/` | Notes on [the move from Cloudflare](docs/migration-from-cloudflare.md), [the guestbook](docs/guestbook.md) and [releasing a version](docs/releasing.md) |
| `reference/arch2kx-site/` | A copy of my old Cloudflare Pages repo, kept for reference and not deployed |
| `SETUP.md`, `CLAUDE.md`, `AGENTS.md` | Laptop setup and notes for coding agents like Claude Code |

## The server

| | |
|---|---|
| Host | `a11n.net` / `www.a11n.net`, pointing at `168.144.163.76` |
| Box | DigitalOcean droplet `a11n`, region `syd1`, 1 vCPU, 1 GB RAM, 35 GB disk |
| OS | Ubuntu 24.04 LTS |
| Web | nginx, with a Let's Encrypt certificate that renews itself |
| Firewall | ufw, open for ssh (22), http (80) and https (443) only |
| DNS | DigitalOcean DNS (Namecheap is the registrar) |

## Getting started

You need an ssh key the box already trusts. Right now that's `id_ed25519_max` and mine. If you
have a different key, send me your `.pub` file and I'll add it.

1. Put `id_ed25519_max` and `id_ed25519_max.pub` in `~/.ssh/` and lock them down:

   ```sh
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/id_ed25519_max
   chmod 644 ~/.ssh/id_ed25519_max.pub
   ```

2. Add this to `~/.ssh/config`:

   ```
   Host a11n a11n.net
     HostName a11n.net
     User root
     IdentityFile ~/.ssh/id_ed25519_max
     IdentitiesOnly yes
   ```

   `IdentitiesOnly yes` matters. Without it ssh tries every key it finds and the server can hang
   up with "Too many authentication failures".

3. Connect with `ssh a11n`. The first time, check that the fingerprint is exactly this before
   typing `yes`. If it's different, type `no` and tell me.

   ```
   ED25519 key fingerprint is SHA256:l8VuensR5dE9CJGg1ExKrUoMb/BWUzXRwZr64a6yhHo
   ```

4. Accept the GitHub invite, clone the repo and install [babashka](https://babashka.org)
   (`brew install borkdude/brew/babashka` on a Mac). The repo is private, so the easiest way to
   sign in is `brew install gh` then `gh auth login`. Then check everything works:

   ```sh
   bb status
   ```

   It should end with `http://a11n.net/ -> 301` and `https://a11n.net/ -> 200`.

On Windows, use PowerShell with `~/.ssh` meaning `C:\Users\<you>\.ssh`, and skip the `chmod` lines.

### If ssh doesn't work

| What you see | What to do |
|---|---|
| `Could not resolve hostname a11n.net` | DNS hasn't reached you yet. Use `168.144.163.76` as `HostName` for now |
| `Permission denied (publickey)` | Check the `Host` line reads `Host a11n a11n.net`, then run `ssh -v a11n` and look for `Offering public key: ... id_ed25519_max` |
| `UNPROTECTED PRIVATE KEY FILE!` | Run `chmod 600 ~/.ssh/id_ed25519_max` |
| `Too many authentication failures` | Add the `IdentitiesOnly yes` line |
| `Connection timed out` | Some school or public Wi-Fi blocks ssh. Try a phone hotspot |

To check your key, run this. It should print
`SHA256:I29UambXPlZItowqYZdzVN7H7dnDzM+o5l6Xxw8TAgY`, which is the key the server trusts:

```sh
ssh-keygen -y -f ~/.ssh/id_ed25519_max | ssh-keygen -lf -
```

If it prints something else you have a different key. Put your `.pub` file in `keys/` (named
`<github-handle>-<what>.pub`) and someone who can already log in runs `bb keys:add`. If it says
"incorrect passphrase" or "invalid format", the key got damaged when it was copied, so copy the
file again instead of pasting its text.

### Working with Claude Code (optional)

Start it from inside the repo folder (`claude`). It reads `CLAUDE.md` on its own. To have it check
your setup, say "Follow SETUP.md and tell me what you find at each step."

## Changing the website

1. Edit files in `site/`. If you change a `.ts` file, run `npx tsc` and commit both files.
2. Preview it with `python3 -m http.server 0 -d site` and open the address it prints. Opening
   `site/index.html` straight from disk breaks the links that start with `/`.
3. Run `bb deploy`. It copies `site/` to the server and the change is live right away.
4. Commit and push so the repo matches what's on the server.

The guestbook runs on Supabase and hCaptcha instead of my server. See
[docs/guestbook.md](docs/guestbook.md).

## Tasks

```
bb info        cheatsheet
bb status      read-only: nginx, firewall, certificate, what http(s) answers
bb provision   install nginx + certbot, firewall rules, nginx site (safe to re-run)
bb deploy      publish site/ to the server
bb tls         get the Let's Encrypt certificate (DNS must resolve first)
bb keys:add    add keys/*.pub to the server (append-only, never removes)
bb keys:remove keys/<name>.pub   take one key off the server (then git rm the file)
bb ssh         open a shell on the box

bb keepalive:setup    give the Supabase keep-alive workflow its GitHub secrets
bb keepalive:run      run the keep-alive on GitHub now and wait for the result
bb keepalive:status   read-only: last keep-alive runs and which secrets are set
```

The tasks use the `a11n` ssh alias. To aim them somewhere else, set `A11N_SSH=root@<ip>`, plus
`A11N_SSH_KEY=<path>` if the key isn't in your ssh config.

## Rebuilding the server

Create a new Ubuntu 24.04 droplet with the specs above, point `a11n.net` and `www` at it in
DigitalOcean DNS, then run:

```sh
bb provision && bb deploy && bb tls
```

## Rules

- Never commit passwords, tokens or private keys. Check `git status` before you commit.
- If you change something on the server by hand, add it to a task in `bb.edn`, or it gets lost
  the next time the server is rebuilt.

## License

[GNU Affero General Public License v3.0](LICENSE), Anyone can use, change and share
this code, but if you run a changed copy as a public website you have to publish your changes
under the same license.

If you fork this, please do it to learn and make something of your own. I'd be unhappy if it was
just a copy of mine. I'm not taking PRs here. If you have an idea, tell me through email or my
socials instead.

## Credits

Chikenuwu for the style of the original site look.
Blue Archive for being my inspiration. (Yes, it sounds corny, I know.)
