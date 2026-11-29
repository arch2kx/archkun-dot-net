# Tags, releases and the repo page

How to mark a version of the site, publish a GitHub Release for it, and keep the repo's About box
and topics up to date. Everything here uses `git` and the GitHub CLI, `gh`. The commands were
checked with gh 2.49.2.

## Which GitHub account

`burinc/a11n-dot-net` is private, so `gh` has to be logged in as an account that can see it.
`gh auth status` shows which account is active. If a command answers `Not Found (HTTP 404)` for
a repo you know exists, it's almost always the wrong account, not a missing repo.

On the owner's laptop, `~/dev/b12n-scripts/bin/github/gh-burinc` runs `gh` as the `burinc`
account. Use it in place of `gh` for every command below.

## What's there now

| | |
|---|---|
| Description | arch2kx's personal site at a11n.net, moved from Cloudflare Pages. Static HTML/CSS/TS on nginx, DigitalOcean droplet managed with babashka tasks |
| Homepage | https://a11n.net |
| Topics | `babashka` `blue-archive` `digitalocean` `hcaptcha` `lets-encrypt` `nginx` `personal-website` `static-site` `supabase` `typescript` |
| Latest release | [v1.1.0](https://github.com/burinc/a11n-dot-net/releases/tag/v1.1.0), "v1.1.0: the guestbook keep-alive moves here", on commit `7a1a4a1` (2026-11-29) |
| Earlier | [v1.0.0](https://github.com/burinc/a11n-dot-net/releases/tag/v1.0.0), "v1.0.0: the site moves to a11n.net", on commit `e9b4085` (2026-11-29) |

## Choosing a version number

Versions look like `v1.2.3`. The numbers mean, from left to right:

- **First (major):** a big change in what the site is, such as a full redesign. `v2.0.0`.
- **Middle (minor):** something new works, such as a new page or the guestbook signing on
  a11n.net. Bump it and set the last number to 0: `v1.0.0` becomes `v1.1.0`.
- **Last (patch):** small fixes, such as a typo, a broken link or a style tweak. `v1.1.0` becomes
  `v1.1.1`.

You don't need a tag for every deploy. Tag when something is worth pointing back to later.

## Making a release, step by step

**1. Make sure what you're tagging is committed, pushed and live.** A tag should point at a commit
that's on GitHub and on the server:

```sh
git status -sb              # first line should be "## main...origin/main", nothing after it
bb deploy && bb status      # if the site changed since the last deploy
```

**2. Write the release notes.** Copy the last release's notes from `docs/releases/` to a new file,
say `docs/releases/v1.1.0.md`, and rewrite it. Say what changed for someone using the site or the
repo, and anything that's still broken. Commit and push it now, before tagging, so the tag
includes its own notes.

If you'd like a first draft, `git log --oneline v1.0.0..HEAD` lists every commit since the last
tag. GitHub can also write one for you; step 4 explains how.

**3. Create the tag and push it.** `-a` makes an *annotated* tag, which stores a message plus who
made it and when. A tag without `-a` is just a name pointing at a commit. Tags aren't pushed with
your commits, so push each one by name:

```sh
git tag -a v1.1.0 -m "v1.1.0: guestbook signing works on a11n.net"
git push origin v1.1.0
```

Check it: `git show v1.1.0 --no-patch` prints the message. `git ls-remote --tags origin` lists
the tags GitHub has.

**4. Create the release from the tag.** `--verify-tag` makes `gh` stop with an error if the tag
isn't on GitHub yet, instead of quietly making a new tag on whatever `main` is:

```sh
gh release create v1.1.0 --repo burinc/a11n-dot-net --verify-tag \
  --title "v1.1.0: guestbook signing works on a11n.net" \
  --notes-file docs/releases/v1.1.0.md
```

Or let GitHub write the notes from your commit messages, then tidy them on the website:

```sh
gh release create v1.1.0 --repo burinc/a11n-dot-net --verify-tag --generate-notes
```

Add `--draft` to either one to save it without publishing, so you can check how it looks first.
`gh release edit v1.1.0 --draft=false` publishes it.

**5. Check it.**

```sh
gh release view v1.1.0 --repo burinc/a11n-dot-net --json tagName,name,isDraft,publishedAt
gh api repos/burinc/a11n-dot-net/releases/latest --jq .tag_name      # should print v1.1.0
```

`gh release view` has no `isLatest` field, and asking for one fails with `Unknown JSON field`.
The `releases/latest` call is how to ask which release GitHub shows as Latest.

GitHub adds `.zip` and `.tar.gz` downloads of the code to every release by itself, so there's
nothing to upload.

## Fixing mistakes

- **Typo in the notes or title:** fix the file and run
  `gh release edit v1.1.0 --repo burinc/a11n-dot-net --notes-file docs/releases/v1.1.0.md`, or
  `--title "..."`. Nothing else changes.
- **Tagged the wrong commit, and nobody has used the tag yet:** delete the release, then the tag
  on GitHub, then the local one, and start again. Ask before doing this to a tag that's been out
  for a while, because anyone who fetched it keeps the old one.
  ```sh
  gh release delete v1.1.0 --repo burinc/a11n-dot-net
  git push origin --delete v1.1.0
  git tag -d v1.1.0
  ```

## The About box and topics

The description, homepage link and topics show on the right of the repo's GitHub page. Update them
when the project changes, for example once the site no longer mentions the move:

```sh
gh repo edit burinc/a11n-dot-net --description "arch2kx's personal site at a11n.net"
gh repo edit burinc/a11n-dot-net --homepage "https://a11n.net"
gh repo edit burinc/a11n-dot-net --add-topic guestbook
gh repo edit burinc/a11n-dot-net --remove-topic hcaptcha
```

Topics are lowercase, with hyphens in place of spaces, and up to 50 characters. You can add or
remove several at once, separated by commas. To see what's set:

```sh
gh repo view burinc/a11n-dot-net --json description,homepageUrl,repositoryTopics \
  --jq '.description, .homepageUrl, ([.repositoryTopics[].name] | join(" "))'
```

When you change any of these, update the "What's there now" table at the top of this file.
