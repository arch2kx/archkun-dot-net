# archkun-dot-net

My personal [website](https://a11n.net). I moved it here from Cloudflare Pages since November 2026.

It's just HTML, CSS, and TypeScript served by nginx on a small DigitalOcean droplet in Sydney.
Everything that touches the server is a `bb` task in this repo, that way I can rebuild it all without
remembering what I typed into it.

Some setup from the move is still not done, mostly for the guestbook. It's listed in
[TODO.md](TODO.md).

## Where's where?

- `site/` is the website. `site/index.html` is the page you see. The `.ts` files in `site/js/` get
  built into `.js` with `npx tsc`, and only the `.js` is deployed.
- `supabase/` is the guestbook's database rules and function. They run on Supabase, not my server.
- `config/nginx/` is the nginx config.
- `bb.edn` has the tasks that set up the server and publish the site.
- `docs/` has longer notes on [server access](docs/server-access.md), the
  [move from Cloudflare](docs/migration-from-cloudflare.md), the [guestbook](docs/guestbook.md) and
  [releasing](docs/releasing.md).
- `reference/arch2kx-site/` is my old site repo, kept around for reference. It isn't deployed.

## Running it locally

```sh
npm install
npx tsc                              # only after changing a .ts file
python3 -m http.server 0 -d site     # prints the port it picked
```

Don't open `site/index.html` straight from disk, the links that start with `/` break. You can
use `npx serve site` too, but it hides `.html` from URLs and nginx doesn't, so the Python one is
closer to what's live.

## Deploying

Edit `site/`, check it locally, run `bb deploy` and it's live. Then commit and push so the repo
matches the server.

You need [babashka](https://babashka.org) for the tasks. `bb info` lists them all. The ones I use
most:

```
bb status     check nginx, the firewall, the certificate and what the site answers
bb deploy     copy site/ to the server
bb provision  set up nginx, certbot and the firewall (safe to re-run)
bb tls        get the Let's Encrypt certificate
bb ssh        open a shell on the box
```

They use an `a11n` ssh alias. To point them at your own server, set `A11N_SSH=root@<ip>`, plus
`A11N_SSH_KEY=<path>` if the key isn't in your ssh config. You'd also have to change the domain in
`config/nginx/a11n.net.conf` and `bb.edn`.

If you change something on the server by hand, put it in a task in `bb.edn` too, or it's gone the
next time I rebuild.

## If you fork this

The guestbook points at my Supabase project, which only accepts signatures from my domain. Yours
won't work until you set up your own Supabase project and hCaptcha site. [docs/guestbook.md](docs/guestbook.md)
explains how it fits together.

## License

[AGPL-3.0](LICENSE). Use it, change it, share it, but if you run a changed copy as a public
website you have to publish your changes too. That covers the code only. The images in
`site/images/` aren't covered, and some of them belong to other people.

Fork it to learn and make something of your own, please. I'd be unhappy if it was just a copy of
mine. I'm not taking PRs, so if you have an idea, email me at archkun2@duck.com or find me on
[GitHub](https://github.com/arch2kx) or [Discord](https://discord.com/invite/Wxg7faaqVz).

## Credits

Chikenuwu for the style of the original site look.
Blue Archive for being my inspiration. (Yes, it sounds corny, I know.)
