# a11n-dot-net

The website and server behind [a11n.net](https://a11n.net). It's arch2kx's personal site,
moved here from Cloudflare Pages (`arch2kx.pages.dev`) in November 2026.

The site is plain HTML, CSS and JavaScript served by nginx on a small DigitalOcean droplet in Sydney. Everything
that changes the server lives in this repo as a `bb` task, so the server can be rebuilt from
scratch and nobody has to remember what they typed into it.

Some setup from the move is still open, mostly for the guestbook. [TODO.md](TODO.md) has the
checklist, and [docs/](docs/) explains each step.

## What's where

| Path | What it is |
|---|---|
| `TODO.md` | Setup still to do, as a checklist. Tick items off as they're done |
| `docs/` | Longer notes: [the move from Cloudflare](docs/migration-from-cloudflare.md), [how the guestbook works](docs/guestbook.md) and [tagging and releasing a version](docs/releasing.md) |
| `site/` | The website. `site/index.html` is the page you see at a11n.net |
| `site/js/*.ts` | TypeScript sources for the scripts. `npx tsc` rebuilds the `.js` next to them; only the `.js` is deployed |
| `package.json`, `tsconfig.json` | The TypeScript compiler setup (`npm install` once, then `npx tsc`) |
| `scripts/preload-images.mjs` | `npm run preload` writes image preload tags into `site/index.html` |
| `.github/workflows/supabase-revive.yml` | Runs every second day on GitHub to stop Supabase pausing the guestbook's project |
| `supabase/` | The guestbook's database rules and its `guestbook-sign` function, which run on Supabase, not on our server |
| `reference/arch2kx-site/` | Untouched copy of the old Cloudflare Pages repo, kept for reference. Not deployed |
| `config/nginx/a11n.net.conf` | The nginx config that serves `site/` |
| `bb.edn` | The tasks that set up the server and publish the site |
| `keys/` | Public ssh keys (`.pub` only) that `bb keys:add` puts on the server |
| `SETUP.md` | Step-by-step laptop setup, written so a coding agent can run it |
| `CLAUDE.md`, `AGENTS.md` | Guide for coding agents such as Claude Code: how the project works and the rules for the server |

## The server

| | |
|---|---|
| Host | `a11n.net` / `www.a11n.net` → `168.144.163.76` |
| Box | DigitalOcean droplet `a11n`, region `syd1`, 1 vCPU, 1 GB RAM, 35 GB disk ($8/mo) |
| OS | Ubuntu 24.04 LTS |
| Web | nginx, with a Let's Encrypt certificate that renews itself |
| Firewall | ufw, open for ssh (22), http (80) and https (443) only |
| DNS | DigitalOcean DNS (Namecheap is the registrar and points at `ns1-3.digitalocean.com`) |

The droplet and its DNS records were created with `bb provision:droplet` from
[b12n-headscale](https://github.com/burinc/b12n-headscale).

## Getting started

You need an ssh key the box already trusts. Right now that's `id_ed25519_max` (and the owner's
own key). If you have a different key, send the owner the contents of your `.pub` file and
they'll add it.

These steps are for macOS or Linux. On Windows, use the same commands in PowerShell (OpenSSH is
built in), with `~/.ssh` meaning `C:\Users\<you>\.ssh`; skip the `chmod` line.

### 1. Put the key in place

Both halves go in `~/.ssh/`: `id_ed25519_max` (private, never share it) and
`id_ed25519_max.pub`. ssh refuses a private key that other users can read, so lock it down:

```sh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_max
chmod 644 ~/.ssh/id_ed25519_max.pub
```

### 2. Tell ssh about the box

Add this to `~/.ssh/config` (create the file if it doesn't exist):

```
Host a11n a11n.net
  HostName a11n.net
  User root
  IdentityFile ~/.ssh/id_ed25519_max
  IdentitiesOnly yes
```

`IdentitiesOnly yes` matters. Without it ssh offers every key it can find, and the server can
hang up with "Too many authentication failures" before it ever gets to the right one.

### 3. Connect

```sh
ssh a11n
```

The first time, ssh asks whether to trust the server. Check that the fingerprint it prints is
exactly this, then type `yes`:

```
ED25519 key fingerprint is SHA256:l8VuensR5dE9CJGg1ExKrUoMb/BWUzXRwZr64a6yhHo
```

If it shows anything else, type `no` and tell the owner. You should land at a
`root@a11n:~#` prompt; `exit` leaves.

### If it doesn't work

| What you see | What to do |
|---|---|
| `Could not resolve hostname a11n.net` | Your network hasn't picked up the DNS yet. Change `HostName` to `168.144.163.76` for now |
| `Permission denied (publickey)` | First check the `Host` line reads `Host a11n a11n.net`: ssh only uses the key when the name you type matches it. Then run `ssh -v a11n` and look for `Offering public key: ... id_ed25519_max`. If it's not there, check the `IdentityFile` path |
| `UNPROTECTED PRIVATE KEY FILE!` | Run the `chmod 600` line from step 1 |
| `Too many authentication failures` | Add the `IdentitiesOnly yes` line |
| `Connection timed out` | Some school or public Wi-Fi blocks ssh. Try another network or a phone hotspot |

#### Checking your key

If you still get `Permission denied`, run these four commands and send the output to the owner.
None of them print anything secret.

```sh
ls -l ~/.ssh/id_ed25519_max*
ssh-keygen -lf ~/.ssh/id_ed25519_max.pub
ssh-keygen -y -f ~/.ssh/id_ed25519_max | ssh-keygen -lf -
ssh -v a11n 2>&1 | grep -E "Offering|Server accepts|Authenticated|denied|identity file|Host key"
```

What the output tells you:

- The private key should show `-rw-------` in the first line. If not, run `chmod 600 ~/.ssh/id_ed25519_max`.
- The second and third commands should both print
  `SHA256:I29UambXPlZItowqYZdzVN7H7dnDzM+o5l6Xxw8TAgY`. That's the key the server trusts. (The
  DigitalOcean dashboard shows the same key in the older MD5 form,
  `13:47:81:86:9e:ee:b7:19:83:1c:5b:9b:ec:70:bc:54`, so don't compare those two against each other.)
- If the second line differs from the third, the `.pub` file doesn't belong to your private key.
  The third line is the one that counts, since it's worked out from the private key itself.
- If the third line is a different `SHA256:`, you have a different key. That's fine: put your
  `.pub` file in `keys/` (named `<github-handle>-<what>.pub`), and someone who can already log in
  runs `bb keys:add`.
- If the third command says "incorrect passphrase" or "invalid format", the private key got
  damaged when it was copied. Copy the file again rather than pasting its text.
- In the `ssh -v` output, look for `Offering public key: ... id_ed25519_max` followed by
  `Server accepts key`. If `id_ed25519_max` is never offered, ssh didn't use your `Host` block:
  check the name you typed matches `Host a11n a11n.net`, and that the `IdentityFile` path is right.

### 4. Get the repo and the tools

Accept the GitHub invite to `burinc/a11n-dot-net` (check your GitHub notifications or email),
then:

```sh
git clone https://github.com/burinc/a11n-dot-net.git
cd a11n-dot-net
```

The repo is private, so git asks you to sign in to GitHub. The easiest way is the GitHub CLI:
`brew install gh`, then `gh auth login` (pick GitHub.com, HTTPS, and "Login with a web
browser"), then the `git clone` above just works. The `id_ed25519_max` key is only for the
server; GitHub doesn't know it, so `git@github.com:` URLs won't work unless you add a key of
your own to your GitHub account.

The tasks need [babashka](https://babashka.org): `brew install borkdude/brew/babashka` on a
Mac, or see its site for other systems. Then check everything is wired up:

```sh
bb status
```

It should end with `http://a11n.net/ -> 301` and `https://a11n.net/ -> 200`.

### 5. Working with Claude Code (optional)

If you use [Claude Code](https://claude.com/claude-code), start it from inside the repo folder
(`cd a11n-dot-net && claude`). It reads `CLAUDE.md` automatically, so it already knows how the
site is deployed and which server commands to ask about first.

To have it check (and fix) this whole setup for you, say:

> Follow SETUP.md and tell me what you find at each step.

[`SETUP.md`](SETUP.md) walks it through the key, the ssh config, the server's host key, the
tools and the GitHub login, checking each before changing anything. After that, a good next
prompt is "run bb status and explain what each line means".

## Changing the website

1. Edit files in `site/`. If you change a `.ts` file in `site/js/`, run `npx tsc` to rebuild
   its `.js`, and commit both.
2. Check it in a browser. Run `python3 -m http.server 0 -d site`. The `0` means "pick any free
   port", and it prints the one it chose. Open that address. Opening `site/index.html` straight
   from disk breaks the links that start with `/`.
3. Run `bb deploy`. It copies `site/` to the server, and the change is live straight away.
4. Commit and push, so the repo always matches what's on the server.

The guestbook is the one part that doesn't live on our server. It runs on Supabase and
hCaptcha, and [docs/guestbook.md](docs/guestbook.md) covers how it works and how to change it.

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

The tasks use the `a11n` ssh alias. To aim them somewhere else, set
`A11N_SSH=root@<ip>`, plus `A11N_SSH_KEY=<path>` if the key isn't in your ssh config.

## Rebuilding the server from nothing

```sh
# in b12n-headscale: droplet + a11n.net and www DNS records
bb provision:droplet --name a11n --region syd1 --size s-1vcpu-1gb-35gb-intel \
   --image ubuntu-24-04-x64 --ssh-key <fingerprint>[,<fingerprint>] \
   --tag kids,a11n --domain a11n.net --dns @
bb provision:droplet ... --dns www

# in this repo
bb provision && bb deploy && bb tls
```

## Rules of the road

- Never commit passwords, tokens or private keys. The `.gitignore` blocks the usual suspects,
  but check `git status` before you commit.
- If you change something on the server by hand, add it to a task in `bb.edn`, or it will be
  lost the next time the server is rebuilt.

## License

[GNU Affero General Public License v3.0](LICENSE), carried over from the old
[arch2kx-site](https://github.com/arch2kx/arch2kx-site) repo. In short, anyone may use, change
and share this code, but if they run a changed copy as a public website they have to publish
their changes under the same license.
