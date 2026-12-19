# DeeDogDevelopment website

The public site at https://www.deedogdevelopment.com/ (custom domain set by `CNAME`), served by GitHub Pages from this repository's `main` branch. Pushing to `main` publishes it; Pages can take a few minutes to update.

| Path | What's there |
| --- | --- |
| `index.html` | The DeeDogDevelopment home page, listing every app. |
| `<app>/index.html` | Each app's page: `fork-and-oven`, `game-closet`, `scorekeeper`, `tallyup-golf`, `arcade-targets`, `switchback`, `rivalry`, `oven-time`, `yesterday`, `forks`. |
| `game-closet/privacy.html`, `game-closet/support.html` | The privacy policy and support pages App Store Connect links to. Keep these URLs. |
| `tallyup-golf/privacy.html`, `tallyup-golf/support.html` | TallyUp Golf's privacy policy and support pages, linked from App Store Connect and the app's Settings. Keep these URLs. |
| `about/art/<game>/index.html` | Art books for Arcade Targets and Switchback, linked from the About page: released art only, built by `~/claude-remote/art-books/build.py public` from the App Store release tags. |
| `deedog/index.html` | DeeDog Outfits: the dressed DeeDog logo for each app, linked from the About page and from the DeeDog on each app page. |
| `assets/` | The stylesheet, logo, favicon, and each app's icon and screenshots in `assets/<app>/`. |

The site used to live in the Game Closet repository under `docs/appstore/site` and was copied here by a publish script; its earlier history is there.

Commits here use the GitHub private email address, so the public history doesn't show a personal one.
