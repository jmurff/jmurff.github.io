# DeeDogDevelopment website

The public site at https://www.deedogdevelopment.com/ (custom domain set by `CNAME`), served by GitHub Pages from this repository's `main` branch. It is plain HTML and one stylesheet with no build step. Pushing to `main` publishes it; Pages can take a few minutes to update.

## Pages

| Path | What's there |
| --- | --- |
| `index.html` | The home page, listing every current app. |
| `<app>/index.html` | Each app's page: `arcade-targets`, `fork-and-oven`, `game-closet`, `grid-and-ink`, `little-tracks`, `midnight-drive`, `pocket-arcade`, `pocket-worlds`, `scorekeeper`, `switchback`, `tallyup-golf`, `the-vault`. |
| `<app>/privacy.html`, `<app>/support.html` | Every app's privacy policy and support pages. App Store Connect and the apps link to them, so keep these URLs. |
| `<app>/whats-new.html` | Version history for `fork-and-oven`, `game-closet`, `scorekeeper`, `switchback` and `tallyup-golf`. The apps link to these too, so keep the URLs. |
| `tallyup-golf/feeds.json` | Not a page: TallyUp Golf reads it to find its course cache. Keep the URL and the format. |
| `about/index.html` | About Jim Murff, with the résumé PDF beside it. |
| `about/art/<game>/index.html` | Art books for Arcade Targets and Switchback, linked from the About page: released art only, built by `~/claude-remote/art-books/build.py public` from the App Store release tags. |
| `deedog/index.html` | DeeDog Outfits: the dressed DeeDog logo for each app, linked from the About page and from the DeeDog on every app page. Outfits for apps that aren't announced yet are titled "Coming soon", with images in `assets/deedog/`. |
| `oven-time/index.html`, `forks/index.html` | Redirects to the Fork&Oven page, for old links to the two ideas that became it. They aren't in the sitemap. |

## Other files

| Path | What it's for |
| --- | --- |
| `assets/` | The stylesheet, logo, favicon, and each app's icon and screenshots in `assets/<app>/`. Game Closet's are in `assets/box/`, `assets/shots/` and `assets/game-closet-icon.png`. Videos are in `assets/video/`. |
| `sitemap.xml`, `robots.txt` | For search engines. |
| `google16e6bbecda2b8e1e.html`, `31c69d349d43d77d512532cf4eca81b5.txt`, `.well-known/kickstart-exchange.txt` | Ownership checks for Google, IndexNow and Kickstart Exchange. Don't delete or rename them. |
| `.nojekyll` | Makes Pages serve the files as they are. |

## Adding a page

- Give it a canonical URL and add it to `sitemap.xml`.
- Copy the navigation, the footer and the Cloudflare Web Analytics script from a current page.
- For a new app, add it to the home page and to the navigation on every page.

This repository is public. Don't commit unlisted previews or drafts here.

The site used to live in the Game Closet repository under `docs/appstore/site` and was copied here by a publish script; its earlier history is there.

Commits here use the GitHub private email address, so the public history doesn't show a personal one.
