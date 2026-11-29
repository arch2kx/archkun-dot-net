# Turning the guestbook keep-alive on

This is a walkthrough for doing it from your own computer, logged in to GitHub as `arch2kx`. It
takes about five minutes. Run every command from the `a11n-dot-net` folder.

## Why it matters

Supabase, where the guestbook's entries live, pauses a free project nobody has used for about a
week. Once it's paused, the guestbook on a11n.net shows "Couldn't load entries" until somebody
restores it by hand.

The workflow `.github/workflows/supabase-revive.yml` stops that. It runs on GitHub every second
day, wakes the project if it's asleep, and reads one entry so the project counts as used. It used
to run from the `arch2kx-site` repo, but that repo is archived and archived repos don't run
workflows. Its last run was 2026-11-27, so do this before about 2026-12-04.

It's in this repo now. It just needs two secrets before it can log in to Supabase.

## What you need

- This repo cloned, with `bb` and `gh` working. [SETUP.md](../SETUP.md) steps 4 and 5 check both.
- `gh` logged in as `arch2kx`. `gh auth status` shows who you are. `arch2kx` is a collaborator on
  `burinc/a11n-dot-net`, and GitHub lets collaborators set a personal repo's secrets.
- Your Supabase login. It has to be the account that owns the project the guestbook uses.

Pull first, so you have the tasks this page uses:

```sh
git pull
bb tasks | grep keepalive
```

You should see `keepalive:setup`, `keepalive:run` and `keepalive:status`.

## 1. Make a Supabase access token

1. Go to https://supabase.com/dashboard/account/tokens and log in.
2. Click "Generate new token". Name it `a11n-dot-net keep-alive` so you know later what it's for.
3. Copy the token. Supabase only shows it once, so keep the page open until step 2 is done.

The token can do anything your Supabase account can, so treat it like a password. Don't paste it
into chat, a commit, a file or a screenshot. The only place it goes is the prompt in the next step.

## 2. Give GitHub the secrets

```sh
bb keepalive:setup
```

It does this, in order:

1. Prints which GitHub account you're using, and stops if it isn't one that can push to the repo.
2. Sets `SUPABASE_ANON_KEY` by itself. That's the public key already in `site/js/guestbook.js`,
   so there's nothing to type.
3. Asks for the access token. Paste it and press Enter. Nothing shows while you paste, which is
   on purpose, so just press Enter once.
4. Lists the secrets. You should see both names with today's date. GitHub never shows the
   values again, not even to you.

## 3. Test it

Don't wait two days for the schedule. Run it now:

```sh
bb keepalive:run
```

It starts the workflow on GitHub, waits for it, and prints each step as it finishes. It ends with
`keep-alive passed`, or with the log of the step that failed:

| Failed step | What's wrong | Fix |
|---|---|---|
| Check project status | The access token is wrong, expired, or from a different Supabase account | Make a new token (step 1), run `bb keepalive:setup` again |
| Restore if paused | The project was asleep and didn't come back within 15 minutes | Run `bb keepalive:run` again. If it keeps failing, restore it from the Supabase dashboard |
| Ping the guestbook table | The anon key is wrong, or the project is still waking up | Run `bb keepalive:run` again in a few minutes |

You can also watch it on GitHub: the repo's Actions tab, then "Supabase keep-alive and
auto-revive".

## Checking on it later

```sh
bb keepalive:status
```

This only reads. It shows the last five runs and which secrets are set. Every run should be a
success, about two days apart. In a terminal `gh` marks a passing run with a green ✓, and a
failing one with a red X. If they've started failing, run `bb keepalive:run` to
see why. The usual cause, months from now, is a token that expired.

When it's done, tick the keep-alive item in [TODO.md](../TODO.md) and commit that.

## Using a different gh

The tasks run plain `gh`. To use another program instead, such as the owner's `gh-burinc`
wrapper, set `A11N_GH`:

```sh
A11N_GH=~/dev/b12n-scripts/bin/github/gh-burinc bb keepalive:status
```
