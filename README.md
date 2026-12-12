# Buge Studio website

This is the source for [bugestudio.website](https://bugestudio.website), the home page for Buge Studio and the apps we ship. It's handwritten HTML, a shared stylesheet and a small JavaScript file. No framework, no bundler, no build step. Push to main and GitHub Pages serves the result a minute later. That's the entire deployment story, and it's deliberate. I've maintained sites where changing a phone number required a toolchain, and I didn't want to do that again.

The site gives the apps one place to live. Release files, screenshots, download links and "how do I support this" questions were spread across chat threads and GitHub issues, so the site collects them: a page per app, an index of everything, a small open-source catalogue, and a thanks page for the people who translated or tested things. Most of it is still plain text, which is the point.

## What's here

Buge App Manager, Buge Files, Buge Code Integrator and Zynox (ZynoxAI) each get a landing page with the same set of things: what it does, a few feature cards, screenshots and a download button. The home page highlights the current products, the softwares page lists all of them, and Buge Store pulls an open-source app catalogue at runtime. Support has its own page, and the thanks page credits contributors. There's a custom 404 too, because the default one looked wrong next to everything else.

## The languages are the messy part

Five copies of everything: English at the root, then `de-DE`, `re-RU`, `tr-TR` and `zh-CN`. When a footer link changes, it changes five times. The release workflows also match the same patterns in each copy. This works, but translations drift. If a page changes and nobody updates the other four, the site quietly disagrees with itself. If you contribute, syncing the locales you can read is the most useful thing you can do.

`re-RU` is an odd tag for Russian. It's been that way long enough that renaming it would break links people already share, so it stays.

## Downloads update themselves

Nobody should hand-edit an APK URL every release, so two GitHub Actions workflows do it. `update-appmanager.yml` watches Buge-App-Manager and `update-files.yml` watches Buge-Files. Every hour, and on demand, they ask the GitHub API for the latest release, pull the version and the first `.apk` asset, and compare that with the version already in the HTML. If it moved, they rewrite the download URL and version strings across the pages and locales, delete the old build from `storage/`, and let the bot commit the change. It's a pile of `sed` over HTML, which is not elegant, but it beats stale links. It does assume the markup keeps its current shape, so a large refactor of the download block can quietly break the match.

## Theme

Styling is Material Design 3, driven by CSS custom properties so light, dark and the two higher-contrast variants share the same markup. Each page checks the system color scheme on load and starts dark when it should. One thing that isn't done: the theme you pick isn't remembered when you move to another page. Every page falls back to the system preference. It's a known rough edge I haven't gotten around to fixing.

## Support

Donations run through Bitcoin (now the default), USDT on TRC20, WeChat Pay and Alipay, with QR codes and a copy button for the addresses. PayPal used to be listed. It isn't anymore, and the old button now lands on a short "this option was cancelled" page rather than a dead link. That's awkward, but it's honest.

## Running it locally

There's nothing to install. Open `index.html`, or serve the root so relative paths behave:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000. Links to bugestudio.website and GitHub still point at the live services, so a few things will be external.

## Known rough edges

- Theme selection isn't persisted across pages.
- Translations drift, and not every locale gets every new detail at the same time.
- The release workflows depend on `sed` matching the current HTML. Refactors can break them silently.
- Buge Store builds its list at runtime; if that data source is down, the page shows nothing useful.
- Everything is duplicated per locale. That's the tradeoff for having no build step.

## Contact

Email: CreepyNightmares@proton.me and buge@bugestudio.website.

Telegram: https://t.me/bugestudio

Code and issues: https://github.com/BugeStudioTeam

Maintained by Buge Studio. If something is broken, an issue or an email both reach us.
