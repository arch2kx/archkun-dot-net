# The guestbook

The guestbook at https://a11n.net/guestbook is the one part of the site that doesn't run on our
server. Two outside services do the work:

- **Supabase** (project ref `dgtypqowdxsmqbygzmnz`) stores the entries in a Postgres table called
  `guestbook`, and runs a small function, `guestbook-sign`, that adds new ones.
- **hCaptcha** shows the "I am human" check and tells the function whether it passed.

Both accounts belong to the site owner. Their settings live in each service's dashboard and none
of it is in this repo, so the setup steps below have to be done by whoever can log in there.

## How a visit works

**Reading** is direct. `site/js/guestbook.js` asks Supabase's REST API for the newest five entries
using the public "anon" key. That key is meant to be public, which is why it's in the JavaScript.
The rules in `supabase/migrations/20261022000000_guestbook_rls.sql` let the anon key read a few
columns and nothing else, so it can't write, edit or delete.

**Signing** goes through the function, because the browser can't be trusted to write directly:

1. The visitor fills in the form and solves the captcha. The browser gets a captcha token.
2. The browser sends name, message, time zone and token to `guestbook-sign`.
3. The function checks the request came from an allowed website (its `ALLOWED_ORIGINS` list).
   Anything else gets `403 forbidden`.
4. It asks hCaptcha whether the token is real, then checks the name is 1 to 50 characters and the
   message 1 to 280.
5. It inserts the row with Supabase's service-role key, which can write. That key only exists as a
   secret inside Supabase. It must never go in this repo or in `site/`.
6. A database trigger refuses inserts once there have been 10 in the last minute, and the visitor
   sees "The guest book is busy".

The code: `site/js/guestbook.ts` (browser), `supabase/functions/guestbook-sign/index.ts` (function),
`supabase/migrations/` (table rules).

## Where it stands

Working since 2026-11-30: reading and signing both work on a11n.net.

Two things were broken after the move. On 2026-11-29 the function still only accepted the old
address (fixed with step 1). After that, signing failed with `sitekey-secret-mismatch`: the
`HCAPTCHA_SECRET` in Supabase came from a different hCaptcha account than the one that owns the
sitekey (fixed with step 2).

To see which sites the function accepts, run this check. This asks the function whether a page on a
given site may call it, the same question a browser asks before signing. It sends no entry.

```sh
for o in https://a11n.net https://www.a11n.net https://arch2kx.pages.dev; do
  curl -s -o /dev/null -X OPTIONS -H "Origin: $o" -H 'Access-Control-Request-Method: POST' \
    -w "%{http_code} allow-origin=%header{access-control-allow-origin}  $o\n" \
    https://dgtypqowdxsmqbygzmnz.supabase.co/functions/v1/guestbook-sign
done
```

What it printed on 2026-11-29, before the fix:

```
204 allow-origin=  https://a11n.net
204 allow-origin=  https://www.a11n.net
204 allow-origin=https://arch2kx.pages.dev  https://arch2kx.pages.dev
```

An empty `allow-origin` means "no". After step 1 below, all three lines should show their own
address.

## Finishing the setup

### 1. Supabase: allow the new domain

Set the function's `ALLOWED_ORIGINS` secret to every site that may sign, comma-separated, no
spaces, no trailing `/`. Keep the old address until it redirects here.

The repo's copy of the function has these as its default, but the live one only falls back to
that default after a redeploy. Setting the secret works whatever version is deployed, so do that.

**From the dashboard:** Supabase project, then Edge Functions, then Secrets. Add or edit
`ALLOWED_ORIGINS` with:

```
https://a11n.net,https://www.a11n.net,https://arch2kx.pages.dev
```

**Or from a terminal**, using the Supabase CLI through `npx` (nothing to install; checked with CLI
3.4.0). `login` opens the browser to sign in. `--remote` names the project, because this folder
isn't linked to one:

```sh
npx supabase login
npx supabase secrets set --remote=dgtypqowdxsmqbygzmnz \
  ALLOWED_ORIGINS=https://a11n.net,https://www.a11n.net,https://arch2kx.pages.dev
npx supabase secrets list --remote=dgtypqowdxsmqbygzmnz   # shows names, not values
```

Secrets reach the function straight away, with no redeploy. Rerun the check above to confirm.

### 2. hCaptcha: allow the new domain

hCaptcha only shows its widget on domains listed for the sitekey
`5722ae92-a69a-44a0-9130-d47eac60fcf6`. In the hCaptcha dashboard, open that site's settings and
add `a11n.net` and `www.a11n.net` next to `arch2kx.pages.dev`.

The function's `HCAPTCHA_SECRET` secret in Supabase must come from **the same hCaptcha account**
that has this sitekey under Sites (account menu, then Settings, then Secrets). A secret from any
other account is still a valid secret, so nothing looks wrong until someone signs, and then
hCaptcha answers `sitekey-secret-mismatch`. `HCAPTCHA_SITEKEY` in Supabase must be the sitekey
above, or left unset.

If this is missing, the captcha box on https://a11n.net/guestbook stays empty or shows a domain
error, and the form answers "Please complete the captcha."

### 3. Keep-alive: stop Supabase pausing the project

Supabase's free plan pauses a project nobody has used for about a week.
`.github/workflows/supabase-revive.yml` runs on GitHub Actions at 03:17 UTC on odd-numbered days
of the month (`17 3 */2 * *`, so roughly every second day). It wakes the project up if it's
paused, then reads one guestbook row so the project counts as used.

It used to run from `arch2kx/arch2kx-site`, which ran it successfully every second day up to
2026-11-27. That repo was archived around then, and GitHub doesn't run workflows in an archived
repo, so the 2026-11-29 run never happened. On 2026-11-29 the file was copied here unchanged.

It reads two repo secrets, `SUPABASE_ACCESS_TOKEN` and `SUPABASE_ANON_KEY`. Three `bb` tasks set
them up and check on them, and [keep-alive-setup.md](keep-alive-setup.md) walks through it:

```sh
bb keepalive:setup     # set both secrets; asks you to paste the access token
bb keepalive:run       # run it on GitHub now and wait for the result
bb keepalive:status    # read-only: last runs and which secrets are set
```

### 4. Prove it

Open https://a11n.net/guestbook, sign it, and check the entry shows up. Then reload to see it come
back from the database. If it fails, the form only says "Something went wrong", whatever the
cause. The browser's developer tools show the real reason: Network tab, the red `guestbook-sign`
POST row, then its Response tab. A `captcha_failed` reply lists hCaptcha's own reason in `codes`.

| What you see | Likely cause |
|---|---|
| Captcha box empty, or a domain error inside it | Step 2 not done |
| A CORS error for `guestbook-sign` in the Console, and "Something went wrong" on the form | Step 1 not done, or a typo in `ALLOWED_ORIGINS`. The browser blocks the request before sending it, so there's no readable reply |
| `403` with `{"error":"forbidden"}` and no `Access-Control-Allow-Origin` header | Step 1 not done for this address |
| `403` with `"codes":["sitekey-secret-mismatch"]` | `HCAPTCHA_SECRET` is from a different hCaptcha account than the sitekey; see step 2 |
| `403` with `"codes":["invalid-input-secret"]` | `HCAPTCHA_SECRET` is wrong or was deleted in hCaptcha |
| `403` with `"codes":["invalid-or-already-seen-response"]` | Captcha expired or used twice; tick it last, then sign straight away |
| `429`, "The guest book is busy" | The 10-per-minute limit; wait a minute |
| Entries don't load at all | The Supabase project is paused; see step 3 |

## Changing the guestbook itself

Edit `site/js/guestbook.ts`, run `npx tsc`, check it locally, then `bb deploy`. That's all for the
browser side.

The function and table rules deploy to Supabase, not with `bb`. After editing them:

```sh
npx supabase functions deploy guestbook-sign --remote=dgtypqowdxsmqbygzmnz
```

Database changes go in a new file in `supabase/migrations/`, and the owner applies them. Talk it
through before changing either, because a mistake there can let anyone write to the table.
