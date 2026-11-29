# Server access

How to get onto the a11n.net box, and how to rebuild it. Most of this only matters if you've been
given access. Everyone else can ignore it.

## The server

| | |
|---|---|
| Host | `a11n.net` / `www.a11n.net`, pointing at `168.144.163.76` |
| Box | DigitalOcean droplet `a11n`, region `syd1`, 1 vCPU, 1 GB RAM, 35 GB disk |
| OS | Ubuntu 24.04 LTS |
| Web | nginx, with a Let's Encrypt certificate that renews itself |
| Firewall | ufw, open for ssh (22), http (80) and https (443) only |
| DNS | DigitalOcean DNS (Namecheap is the registrar) |

## Getting in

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

4. Check everything works from the repo folder:

   ```sh
   bb status
   ```

   It should end with `http://a11n.net/ -> 301` and `https://a11n.net/ -> 200`.

On Windows, use PowerShell with `~/.ssh` meaning `C:\Users\<you>\.ssh`, and skip the `chmod` lines.

## If ssh doesn't work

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

## Working with Claude Code (optional)

Start it from inside the repo folder (`claude`). It reads `CLAUDE.md` on its own. To have it check
your setup, say "Follow SETUP.md and tell me what you find at each step."

## Rebuilding the server

Create a new Ubuntu 24.04 droplet with the specs above, point `a11n.net` and `www` at it in
DigitalOcean DNS, then run:

```sh
bb provision && bb deploy && bb tls
```
