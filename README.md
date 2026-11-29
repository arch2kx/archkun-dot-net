# a11n-dot-net

The website and server behind [a11n.net](https://a11n.net). Right now it's a "coming soon"
page, and the plan is to turn it into whatever we want to build next.

The page is plain HTML served by nginx on a small DigitalOcean droplet in Sydney. Everything
that changes the server lives in this repo as a `bb` task, so the server can be rebuilt from
scratch and nobody has to remember what they typed into it.

## What's where

| Path | What it is |
|---|---|
| `site/` | The website. `site/index.html` is the page you see at a11n.net |
| `config/nginx/a11n.net.conf` | The nginx config that serves `site/` |
| `bb.edn` | The tasks that set up the server and publish the site |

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

You need [babashka](https://babashka.org) (`brew install borkdude/brew/babashka`) and an ssh
key that's been added to the box. Ask the repo owner to add yours: send them the contents of your
`~/.ssh/id_ed25519.pub` (run `ssh-keygen -t ed25519` first if you don't have one).

Then add this to `~/.ssh/config` so `ssh a11n` and the tasks know where to go:

```
Host a11n
  HostName a11n.net
  User root
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

Check it works with `bb status`.

## Changing the website

1. Edit `site/index.html` (or add more files to `site/`).
2. Open the file in your browser to check it looks right.
3. Run `bb deploy`. It copies `site/` to the server, and the change is live straight away.
4. Commit and push, so the repo always matches what's on the server.

## Tasks

```
bb info        cheatsheet
bb status      read-only: nginx, firewall, certificate, what http(s) answers
bb provision   install nginx + certbot, firewall rules, nginx site (safe to re-run)
bb deploy      publish site/ to the server
bb tls         get the Let's Encrypt certificate (DNS must resolve first)
bb ssh         open a shell on the box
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
