# SETUP.md: get a laptop ready to work on a11n.net

Written so a coding agent (Claude Code or similar) can follow it. Start the agent inside this
repo and say:

> Follow SETUP.md and tell me what you find at each step.

Each step checks first and only changes something when the check fails, so it's safe to run
again on a laptop that's half set up. Works on Linux and macOS.

**Agent rules for this file:**

- Never create, overwrite, rename or delete `~/.ssh/id_ed25519_max` or `~/.ssh/id_ed25519_max.pub`.
  That key comes from the owner. If it's missing or wrong, stop and tell the person to get the
  file from the owner (USB stick, not chat or email).
- Never print the private key (`cat ~/.ssh/id_ed25519_max` is off limits). Fingerprints and the
  `.pub` file are fine to show.
- Don't run `ssh-keygen` to make a new key. A new key won't be trusted by the server, which is
  what went wrong the first time this laptop was set up.
- Ask before deleting anything.

## Expected values

| What | Value |
|---|---|
| Key the server trusts | `SHA256:I29UambXPlZItowqYZdzVN7H7dnDzM+o5l6Xxw8TAgY` |
| Server host key (shown on first connect) | `SHA256:l8VuensR5dE9CJGg1ExKrUoMb/BWUzXRwZr64a6yhHo` |
| Server | `a11n.net` = `168.144.163.76`, user `root` |

## Step 1: the key

```sh
ls -l ~/.ssh/id_ed25519_max ~/.ssh/id_ed25519_max.pub
ssh-keygen -y -f ~/.ssh/id_ed25519_max | ssh-keygen -lf -
```

- The fingerprint must be `SHA256:I29UambXPlZItowqYZdzVN7H7dnDzM+o5l6Xxw8TAgY`. If it's anything
  else, or the file is missing: **stop** and tell the person to copy `id_ed25519_max` and
  `id_ed25519_max.pub` from the owner again.
- If the private key isn't `-rw-------`, fix it:
  `chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519_max && chmod 644 ~/.ssh/id_ed25519_max.pub`.
- If `~/.ssh/id_ed25519_a11n_new` exists, it's an old key the server no longer accepts. Offer to
  delete it (both files), and only do it if the person says yes.

## Step 2: the ssh config

```sh
grep -n -A5 -E '^Host .*\ba11n\b' ~/.ssh/config
```

It should show exactly this block:

```
Host a11n a11n.net
  HostName a11n.net
  User root
  IdentityFile ~/.ssh/id_ed25519_max
  IdentitiesOnly yes
```

- No block: append it to `~/.ssh/config` (create the file with `chmod 600` if needed). Don't
  touch the rest of the file.
- A block that differs: show the person the difference and fix just that block.

## Step 3: connect

```sh
ssh -o BatchMode=yes a11n 'echo ok as $(whoami)@$(hostname)'
```

- Expected: `ok as root@a11n`.
- `Host key verification failed` on a first connect: check the host key before trusting it.
  `ssh-keyscan -t ed25519 a11n.net 2>/dev/null | ssh-keygen -lf -` must print
  `SHA256:l8VuensR5dE9CJGg1ExKrUoMb/BWUzXRwZr64a6yhHo`. If it matches, run
  `ssh -o StrictHostKeyChecking=accept-new a11n true` once. If it doesn't match, stop and tell
  the owner.
- `REMOTE HOST IDENTIFICATION HAS CHANGED`: stop and tell the owner. Don't remove the old entry
  on your own.
- `Permission denied (publickey)`: run
  `ssh -v a11n 2>&1 | grep -E "Offering|Server accepts|denied"`. The offered key must be
  `id_ed25519_max` with the fingerprint above. If it is and it's still refused, the owner needs
  to check the server.
- `Could not resolve hostname`: try `ssh -o HostName=168.144.163.76 a11n true`. If that works,
  the network's DNS is behind; it sorts itself out.
- Timeout: the network blocks port 22. Try another network or a phone hotspot.

## Step 4: tools

```sh
git --version; bb --version; gh --version
```

Install what's missing:

| Tool | Arch Linux | Other Linux | macOS |
|---|---|---|---|
| babashka (`bb`) | `yay -S babashka-bin` | `bash <(curl -s https://raw.githubusercontent.com/babashka/babashka/master/install) --dir ~/.local/bin` | `brew install borkdude/brew/babashka` |
| GitHub CLI (`gh`) | `sudo pacman -S github-cli` | see https://cli.github.com | `brew install gh` |
| `rsync` (used by `bb deploy`) | `sudo pacman -S rsync` | package manager | built in |

Ask before running anything with `sudo`.

## Step 5: GitHub

```sh
gh auth status
git -C "$(git rev-parse --show-toplevel)" remote -v
```

- Not logged in: the person runs `gh auth login` themselves (GitHub.com, HTTPS, web browser).
  It opens a browser, so the agent can't do it for them.
- Then `git pull` should work. If it says the repo isn't found, the GitHub account hasn't been
  given access yet.

## Step 6: prove it all works

```sh
bb status
```

Expected at the end:

```
http://a11n.net/ -> 301
https://a11n.net/ -> 200
```

Then a no-op deploy, which shows nothing changes when `site/` already matches the server:

```sh
rsync -azn --delete --itemize-changes site/ a11n:/var/www/a11n.net/
```

Lines like `.f....og... index.html` are fine: the `o` and `g` only mean file ownership differs
between the laptop and the server, and `bb deploy` sets that anyway. A `>f` or `c` in the first
columns means that file's content differs from what's live. Either way, exit code 0 means the
deploy path works. Report back
what each step found, and you're done: the everyday loop is in `CLAUDE.md`.
